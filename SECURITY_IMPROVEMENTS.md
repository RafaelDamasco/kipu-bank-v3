# Melhorias de Segurança - KipuBankV3
## Exemplos de Código e Testes

Este documento complementa o Relatório de Análise de Ameaças com exemplos práticos de código para implementar as mitigações recomendadas.

---

## 1. Proteção de Slippage

### 1.1 Implementação

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract KipuBankV3Improved {
    
    // Adicionar evento para tracking de slippage
    event SlippageProtectionTriggered(
        address indexed user,
        uint256 expected,
        uint256 minimum,
        uint256 actual
    );
    
    /**
     * @notice Deposita ETH e converte para USDC com proteção de slippage
     * @param minUsdcOut Quantidade mínima de USDC aceitável
     */
    function depositETH(uint256 minUsdcOut) 
        public 
        payable 
        nonReentrant 
        whenNotPaused 
    {
        require(msg.value > 0, "Amount must be greater than zero");
        require(minUsdcOut > 0, "Must specify minimum output");
        
        // Obter preço do oracle
        uint256 ethPrice = getLatestETHPrice();
        
        // Calcular USDC esperado
        // ETH tem 18 decimais, USDC tem 6, oracle tem 8
        // msg.value (18 decimais) * ethPrice (8 decimais) / 1e20 = USDC (6 decimais)
        uint256 expectedUsdc = (msg.value * ethPrice) / 1e20;
        
        // Calcular mínimo aceitável (5% slippage)
        uint256 minAcceptable = (expectedUsdc * 9500) / 10000;
        
        // Validar que usuário não está aceitando slippage excessivo
        require(minUsdcOut >= minAcceptable, "Slippage tolerance too high");
        
        // Registrar saldo antes do swap
        uint256 beforeBalance = usdc.balanceOf(address(this));
        
        // Preparar comando de swap
        bytes memory commands = abi.encodePacked(Commands.V3_SWAP_EXACT_IN);
        
        bytes memory swapData = abi.encode(
            address(0),            // tokenIn (ETH)
            address(usdc),         // tokenOut
            address(this),         // recipient
            true,                  // unwrap ETH flag
            msg.value,             // amountIn
            minUsdcOut             // amountOutMinimum - PROTEÇÃO REAL
        );
        
        bytes[] memory inputs = new bytes[](1);
        inputs[0] = swapData;
        
        // Executar swap
        universalRouter.execute{value: msg.value}(
            commands, 
            inputs, 
            block.timestamp + 300
        );
        
        // Calcular USDC recebido
        uint256 afterBalance = usdc.balanceOf(address(this));
        uint256 usdcReceived = afterBalance - beforeBalance;
        
        // Verificar que recebemos pelo menos o mínimo
        require(usdcReceived >= minUsdcOut, "Slippage too high");
        
        // Verificar bank cap usando saldo real
        uint256 currentBalance = usdc.balanceOf(address(this));
        require(currentBalance <= bankCapUSD, "Bank cap exceeded");
        
        // Atualizar contabilidade
        balances[msg.sender][address(usdc)] += usdcReceived;
        totalDeposited += usdcReceived;
        depositCount++;
        
        // Emitir eventos
        emit DepositMade(msg.sender, address(usdc), usdcReceived);
        
        if (usdcReceived < expectedUsdc * 95 / 100) {
            emit SlippageProtectionTriggered(
                msg.sender,
                expectedUsdc,
                minUsdcOut,
                usdcReceived
            );
        }
    }
    
    /**
     * @notice Calcula o mínimo de USDC esperado para um depósito de ETH
     * @param ethAmount Quantidade de ETH a depositar
     * @param maxSlippageBps Slippage máximo em basis points (500 = 5%)
     * @return minUsdcOut Quantidade mínima de USDC
     */
    function calculateMinUsdcOut(uint256 ethAmount, uint256 maxSlippageBps) 
        public 
        view 
        returns (uint256 minUsdcOut) 
    {
        require(maxSlippageBps <= 1000, "Max slippage is 10%");
        
        uint256 ethPrice = getLatestETHPrice();
        uint256 expectedUsdc = (ethAmount * ethPrice) / 1e20;
        minUsdcOut = (expectedUsdc * (10000 - maxSlippageBps)) / 10000;
    }
}
```

### 1.2 Testes

```solidity
// test/KipuBankV3.slippage.t.sol
pragma solidity ^0.8.24;

import "forge-std/Test.sol";
import "../src/KipuBankV3Improved.sol";

contract KipuBankV3SlippageTest is Test {
    KipuBankV3Improved public bank;
    
    function setUp() public {
        // Setup...
    }
    
    function testDepositETHWithAcceptableSlippage() public {
        uint256 depositAmount = 1 ether;
        uint256 minUsdcOut = bank.calculateMinUsdcOut(depositAmount, 500); // 5%
        
        vm.prank(user);
        bank.depositETH{value: depositAmount}(minUsdcOut);
        
        assertGt(bank.getVaultBalance(user), 0);
    }
    
    function testDepositETHRevertsWithExcessiveSlippage() public {
        uint256 depositAmount = 1 ether;
        uint256 minUsdcOut = 1; // Aceita 99.99% slippage
        
        vm.prank(user);
        vm.expectRevert("Slippage tolerance too high");
        bank.depositETH{value: depositAmount}(minUsdcOut);
    }
    
    function testDepositETHRevertsWhenSwapReturnsLessThanMin() public {
        // Simular swap que retorna menos que o mínimo
        uint256 depositAmount = 1 ether;
        uint256 minUsdcOut = 2000e6; // Espera 2000 USDC
        
        vm.prank(user);
        vm.expectRevert("Slippage too high");
        bank.depositETH{value: depositAmount}(minUsdcOut);
    }
    
    function testFuzz_SlippageProtection(
        uint256 depositAmount,
        uint256 slippageBps
    ) public {
        vm.assume(depositAmount > 0.01 ether && depositAmount < 100 ether);
        vm.assume(slippageBps <= 1000); // Max 10%
        
        uint256 minUsdcOut = bank.calculateMinUsdcOut(depositAmount, slippageBps);
        
        vm.deal(user, depositAmount);
        vm.prank(user);
        
        // Deve funcionar com slippage razoável
        if (slippageBps <= 500) {
            bank.depositETH{value: depositAmount}(minUsdcOut);
            assertGt(bank.getVaultBalance(user), 0);
        }
    }
}
```

---

## 2. Validação de Oracle

### 2.1 Implementação

```solidity
contract KipuBankV3Improved {
    
    // Configurações de validação do oracle
    uint256 public constant ORACLE_TIMEOUT = 3600; // 1 hora
    uint256 public constant MIN_ETH_PRICE = 500e8; // $500
    uint256 public constant MAX_ETH_PRICE = 10000e8; // $10,000
    
    event OraclePriceUsed(
        uint256 price,
        uint256 timestamp,
        uint80 roundId
    );
    
    event OracleValidationFailed(
        string reason,
        int256 price,
        uint256 updatedAt
    );
    
    /**
     * @notice Obtém o preço do ETH do oracle com validações completas
     * @return price Preço do ETH em USD com 8 decimais
     */
    function getLatestETHPrice() public view returns (uint256 price) {
        (
            uint80 roundId,
            int256 answer,
            uint256 startedAt,
            uint256 updatedAt,
            uint80 answeredInRound
        ) = ethUsdPriceFeed.latestRoundData();
        
        // Validação 1: Preço deve ser positivo
        require(answer > 0, "Oracle: Invalid price");
        
        // Validação 2: Timestamp deve ser válido
        require(updatedAt > 0, "Oracle: Invalid timestamp");
        require(startedAt > 0, "Oracle: Invalid started timestamp");
        
        // Validação 3: Preço não pode estar stale
        require(
            block.timestamp - updatedAt <= ORACLE_TIMEOUT,
            "Oracle: Price too old"
        );
        
        // Validação 4: Round deve estar completo
        require(
            answeredInRound >= roundId,
            "Oracle: Stale round"
        );
        
        // Validação 5: Sanity check - preço deve estar em range razoável
        require(
            answer >= int256(MIN_ETH_PRICE) && answer <= int256(MAX_ETH_PRICE),
            "Oracle: Price out of bounds"
        );
        
        price = uint256(answer);
        
        emit OraclePriceUsed(price, updatedAt, roundId);
    }
    
    /**
     * @notice Verifica se o oracle está funcionando corretamente
     * @return isHealthy True se oracle está saudável
     * @return reason Razão se não estiver saudável
     */
    function checkOracleHealth() 
        public 
        view 
        returns (bool isHealthy, string memory reason) 
    {
        try this.getLatestETHPrice() returns (uint256) {
            return (true, "");
        } catch Error(string memory _reason) {
            return (false, _reason);
        } catch {
            return (false, "Unknown oracle error");
        }
    }
}
```

### 2.2 Testes

```solidity
// test/KipuBankV3.oracle.t.sol
pragma solidity ^0.8.24;

import "forge-std/Test.sol";

contract KipuBankV3OracleTest is Test {
    
    function testOracleRejectsStalePrice() public {
        // Avançar tempo para tornar preço stale
        vm.warp(block.timestamp + 2 hours);
        
        vm.expectRevert("Oracle: Price too old");
        bank.getLatestETHPrice();
    }
    
    function testOracleRejectsZeroPrice() public {
        // Configurar mock para retornar preço zero
        mockOracle.setPrice(0);
        
        vm.expectRevert("Oracle: Invalid price");
        bank.getLatestETHPrice();
    }
    
    function testOracleRejectsNegativePrice() public {
        mockOracle.setPrice(-1);
        
        vm.expectRevert("Oracle: Invalid price");
        bank.getLatestETHPrice();
    }
    
    function testOracleRejectsPriceOutOfBounds() public {
        // Preço muito alto
        mockOracle.setPrice(15000e8);
        vm.expectRevert("Oracle: Price out of bounds");
        bank.getLatestETHPrice();
        
        // Preço muito baixo
        mockOracle.setPrice(100e8);
        vm.expectRevert("Oracle: Price out of bounds");
        bank.getLatestETHPrice();
    }
    
    function testOracleRejectsStaleRound() public {
        // answeredInRound < roundId indica round incompleto
        mockOracle.setRoundData(
            100, // roundId
            1500e8, // price
            block.timestamp,
            block.timestamp,
            99 // answeredInRound < roundId
        );
        
        vm.expectRevert("Oracle: Stale round");
        bank.getLatestETHPrice();
    }
    
    function testOracleHealthCheck() public {
        (bool isHealthy, string memory reason) = bank.checkOracleHealth();
        assertTrue(isHealthy);
        assertEq(reason, "");
    }
}
```

---

## 3. Whitelist de Tokens

### 3.1 Implementação

```solidity
contract KipuBankV3Improved {
    
    mapping(address => bool) public allowedTokens;
    mapping(address => TokenInfo) public tokenInfo;
    
    struct TokenInfo {
        bool isAllowed;
        uint8 decimals;
        bool hasFeeOnTransfer;
        uint256 addedAt;
    }
    
    event TokenAllowedUpdated(
        address indexed token,
        bool allowed,
        uint8 decimals
    );
    
    event FeeOnTransferDetected(
        address indexed token,
        uint256 expected,
        uint256 actual
    );
    
    /**
     * @notice Adiciona token à whitelist
     * @param token Endereço do token
     * @param decimals Decimais do token
     */
    function setTokenAllowed(
        address token,
        bool allowed,
        uint8 decimals
    ) external onlyRole(BANK_MANAGER_ROLE) {
        require(token != address(0), "Invalid token");
        require(token != address(usdc), "Cannot whitelist USDC");
        
        if (allowed) {
            require(decimals > 0 && decimals <= 18, "Invalid decimals");
            
            tokenInfo[token] = TokenInfo({
                isAllowed: true,
                decimals: decimals,
                hasFeeOnTransfer: false,
                addedAt: block.timestamp
            });
        } else {
            delete tokenInfo[token];
        }
        
        allowedTokens[token] = allowed;
        emit TokenAllowedUpdated(token, allowed, decimals);
    }
    
    /**
     * @notice Deposita token arbitrário com proteções
     */
    function depositArbitraryToken(
        address token,
        uint256 amount,
        uint256 minUsdcOut
    ) external nonReentrant whenNotPaused {
        require(amount > 0, "Amount must be greater than zero");
        require(token != address(0), "Invalid token");
        require(token != address(usdc), "Use direct USDC deposit");
        require(allowedTokens[token], "Token not whitelisted");
        require(minUsdcOut > 0, "Must specify minimum output");
        
        // Detectar fee-on-transfer
        uint256 balanceBefore = IERC20(token).balanceOf(address(this));
        IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
        uint256 balanceAfter = IERC20(token).balanceOf(address(this));
        uint256 actualReceived = balanceAfter - balanceBefore;
        
        if (actualReceived != amount) {
            emit FeeOnTransferDetected(token, amount, actualReceived);
            revert("Fee-on-transfer tokens not supported");
        }
        
        // Aprovar para router
        IERC20(token).forceApprove(address(universalRouter), actualReceived);
        
        // Executar swap
        uint256 usdcBefore = usdc.balanceOf(address(this));
        _swapExactInputSingle(token, address(usdc), actualReceived, minUsdcOut);
        uint256 usdcAfter = usdc.balanceOf(address(this));
        uint256 usdcReceived = usdcAfter - usdcBefore;
        
        require(usdcReceived >= minUsdcOut, "Slippage too high");
        
        // Verificar bank cap
        require(usdcAfter <= bankCapUSD, "Bank cap exceeded");
        
        // Atualizar contabilidade
        balances[msg.sender][address(usdc)] += usdcReceived;
        totalDeposited += usdcReceived;
        depositCount++;
        
        emit DepositMade(msg.sender, address(usdc), usdcReceived);
    }
}
```

### 3.2 Testes

```solidity
// test/KipuBankV3.whitelist.t.sol
contract KipuBankV3WhitelistTest is Test {
    
    function testDepositRevertsForNonWhitelistedToken() public {
        MockERC20 randomToken = new MockERC20("Random", "RND");
        
        vm.prank(user);
        vm.expectRevert("Token not whitelisted");
        bank.depositArbitraryToken(address(randomToken), 100e18, 1);
    }
    
    function testDepositWorksForWhitelistedToken() public {
        MockERC20 token = new MockERC20("Test", "TST");
        
        // Admin adiciona à whitelist
        vm.prank(admin);
        bank.setTokenAllowed(address(token), true, 18);
        
        // User deposita
        token.mint(user, 100e18);
        vm.startPrank(user);
        token.approve(address(bank), 100e18);
        bank.depositArbitraryToken(address(token), 100e18, 1);
        vm.stopPrank();
        
        assertGt(bank.getVaultBalance(user), 0);
    }
    
    function testDetectsFeeOnTransferToken() public {
        MockFeeOnTransferToken feeToken = new MockFeeOnTransferToken();
        
        vm.prank(admin);
        bank.setTokenAllowed(address(feeToken), true, 18);
        
        feeToken.mint(user, 100e18);
        vm.startPrank(user);
        feeToken.approve(address(bank), 100e18);
        
        vm.expectRevert("Fee-on-transfer tokens not supported");
        bank.depositArbitraryToken(address(feeToken), 100e18, 1);
        vm.stopPrank();
    }
    
    function testCannotWhitelistUSDC() public {
        vm.prank(admin);
        vm.expectRevert("Cannot whitelist USDC");
        bank.setTokenAllowed(address(usdc), true, 6);
    }
}
```

---

## 4. Funções de Emergência

### 4.1 Implementação

```solidity
import "@openzeppelin/contracts/security/Pausable.sol";

contract KipuBankV3Improved is AccessControl, ReentrancyGuard, Pausable {
    
    uint256 public emergencyTimestamp;
    uint256 public constant EMERGENCY_TIMELOCK = 7 days;
    
    event EmergencyPaused(address indexed by, uint256 timestamp);
    event EmergencyUnpaused(address indexed by, uint256 timestamp);
    event EmergencyWithdraw(
        address indexed token,
        address indexed to,
        uint256 amount
    );
    
    /**
     * @notice Pausa o contrato em caso de emergência
     */
    function pause() external onlyRole(DEFAULT_ADMIN_ROLE) {
        _pause();
        emergencyTimestamp = block.timestamp;
        emit EmergencyPaused(msg.sender, block.timestamp);
    }
    
    /**
     * @notice Despausa o contrato
     */
    function unpause() external onlyRole(DEFAULT_ADMIN_ROLE) {
        _unpause();
        emergencyTimestamp = 0;
        emit EmergencyUnpaused(msg.sender, block.timestamp);
    }
    
    /**
     * @notice Saque de emergência com timelock
     * @dev Só pode ser chamado após 7 dias de pausa
     */
    function emergencyWithdraw(
        address token,
        address to,
        uint256 amount
    ) external onlyRole(DEFAULT_ADMIN_ROLE) {
        require(paused(), "Only in emergency");
        require(emergencyTimestamp > 0, "Emergency not initiated");
        require(
            block.timestamp >= emergencyTimestamp + EMERGENCY_TIMELOCK,
            "Timelock active"
        );
        require(to != address(0), "Invalid recipient");
        require(amount > 0, "Invalid amount");
        
        IERC20(token).safeTransfer(to, amount);
        emit EmergencyWithdraw(token, to, amount);
    }
    
    /**
     * @notice Todas as funções críticas devem usar whenNotPaused
     */
    function depositETH(uint256 minUsdcOut) 
        public 
        payable 
        nonReentrant 
        whenNotPaused 
    {
        // ...
    }
    
    function depositArbitraryToken(
        address token,
        uint256 amount,
        uint256 minUsdcOut
    ) external nonReentrant whenNotPaused {
        // ...
    }
    
    function withdraw(uint256 amount) 
        external 
        nonReentrant 
        whenNotPaused 
    {
        // ...
    }
}
```

### 4.2 Testes

```solidity
// test/KipuBankV3.emergency.t.sol
contract KipuBankV3EmergencyTest is Test {
    
    function testPauseStopsDeposits() public {
        vm.prank(admin);
        bank.pause();
        
        vm.prank(user);
        vm.expectRevert("Pausable: paused");
        bank.depositETH{value: 1 ether}(1);
    }
    
    function testPauseStopsWithdrawals() public {
        // User deposita primeiro
        vm.prank(user);
        bank.depositETH{value: 1 ether}(1);
        
        // Admin pausa
        vm.prank(admin);
        bank.pause();
        
        // User não consegue sacar
        vm.prank(user);
        vm.expectRevert("Pausable: paused");
        bank.withdraw(1);
    }
    
    function testUnpauseRestoresFunction() public {
        vm.prank(admin);
        bank.pause();
        
        vm.prank(admin);
        bank.unpause();
        
        // Deve funcionar novamente
        vm.prank(user);
        bank.depositETH{value: 1 ether}(1);
    }
    
    function testEmergencyWithdrawRequiresTimelock() public {
        vm.prank(admin);
        bank.pause();
        
        // Tentar sacar imediatamente
        vm.prank(admin);
        vm.expectRevert("Timelock active");
        bank.emergencyWithdraw(address(usdc), admin, 1000e6);
    }
    
    function testEmergencyWithdrawWorksAfterTimelock() public {
        // Depositar primeiro
        vm.prank(user);
        bank.depositETH{value: 1 ether}(1);
        
        // Pausar
        vm.prank(admin);
        bank.pause();
        
        // Avançar tempo
        vm.warp(block.timestamp + 7 days + 1);
        
        // Sacar
        uint256 balance = usdc.balanceOf(address(bank));
        vm.prank(admin);
        bank.emergencyWithdraw(address(usdc), admin, balance);
        
        assertEq(usdc.balanceOf(admin), balance);
    }
    
    function testOnlyAdminCanPause() public {
        vm.prank(user);
        vm.expectRevert(); // AccessControl revert
        bank.pause();
    }
}
```

---

## 5. Testes de Invariantes

### 5.1 Setup para Echidna

```solidity
// test/echidna/KipuBankV3Invariants.sol
pragma solidity ^0.8.24;

contract KipuBankV3Invariants {
    KipuBankV3 bank;
    MockUSDC usdc;
    
    constructor() {
        // Setup
        usdc = new MockUSDC();
        bank = new KipuBankV3(...);
    }
    
    /**
     * @notice Invariante 1: Saldo do contrato >= soma dos saldos dos usuários
     */
    function echidna_balance_conservation() public view returns (bool) {
        uint256 contractBalance = usdc.balanceOf(address(bank));
        uint256 totalUserBalances = bank.totalDeposited();
        return contractBalance >= totalUserBalances;
    }
    
    /**
     * @notice Invariante 2: totalDeposited nunca excede bank cap
     */
    function echidna_bank_cap_respected() public view returns (bool) {
        return bank.totalDeposited() <= bank.bankCapUSD();
    }
    
    /**
     * @notice Invariante 3: Contadores são monotônicos
     */
    function echidna_counters_monotonic() public view returns (bool) {
        // Requer tracking de valores anteriores
        return true; // Implementar lógica
    }
}
```

### 5.2 Fuzzing com Foundry

```solidity
// test/invariant/KipuBankV3.invariant.t.sol
contract KipuBankV3InvariantTest is Test {
    KipuBankV3 bank;
    Handler handler;
    
    function setUp() public {
        // Setup
        bank = new KipuBankV3(...);
        handler = new Handler(bank);
        
        targetContract(address(handler));
    }
    
    function invariant_balanceConservation() public {
        uint256 contractBalance = usdc.balanceOf(address(bank));
        uint256 totalDeposited = bank.totalDeposited();
        
        assertGe(contractBalance, totalDeposited);
    }
    
    function invariant_bankCapRespected() public {
        assertLe(bank.totalDeposited(), bank.bankCapUSD());
    }
    
    function invariant_noNegativeBalances() public {
        // Verificar que nenhum usuário tem saldo negativo
        // Solidity 0.8+ previne underflow, mas testar mesmo assim
    }
}

contract Handler {
    KipuBankV3 bank;
    address[] public users;
    
    constructor(KipuBankV3 _bank) {
        bank = _bank;
    }
    
    function depositETH(uint256 amount) public {
        amount = bound(amount, 0.01 ether, 10 ether);
        vm.deal(msg.sender, amount);
        bank.depositETH{value: amount}(1);
        users.push(msg.sender);
    }
    
    function withdraw(uint256 userIndex, uint256 amount) public {
        if (users.length == 0) return;
        userIndex = bound(userIndex, 0, users.length - 1);
        address user = users[userIndex];
        
        uint256 balance = bank.getVaultBalance(user);
        if (balance == 0) return;
        
        amount = bound(amount, 1, balance);
        vm.prank(user);
        bank.withdraw(amount);
    }
}
```

---

## 6. Testes de Integração com Fork

```solidity
// test/fork/KipuBankV3.fork.t.sol
contract KipuBankV3ForkTest is Test {
    KipuBankV3 bank;
    
    address constant UNISWAP_ROUTER = 0x...;
    address constant USDC = 0x...;
    address constant CHAINLINK_ETH_USD = 0x...;
    
    function setUp() public {
        // Fork mainnet
        vm.createSelectFork("mainnet");
        
        // Deploy com contratos reais
        bank = new KipuBankV3(
            UNISWAP_ROUTER,
            USDC,
            CHAINLINK_ETH_USD,
            1_000_000e6,
            100_000e6
        );
    }
    
    function testDepositETHWithRealUniswap() public {
        uint256 depositAmount = 1 ether;
        
        vm.deal(user, depositAmount);
        vm.prank(user);
        
        uint256 minUsdcOut = bank.calculateMinUsdcOut(depositAmount, 500);
        bank.depositETH{value: depositAmount}(minUsdcOut);
        
        uint256 balance = bank.getVaultBalance(user);
        assertGt(balance, 0);
        
        // Verificar que recebeu quantidade razoável
        uint256 ethPrice = bank.getLatestETHPrice();
        uint256 expectedUsdc = (depositAmount * ethPrice) / 1e20;
        
        // Balance deve estar dentro de 5% do esperado
        assertApproxEqRel(balance, expectedUsdc, 0.05e18);
    }
    
    function testWithdrawWithRealUSDC() public {
        // Depositar primeiro
        vm.deal(user, 1 ether);
        vm.prank(user);
        bank.depositETH{value: 1 ether}(1);
        
        uint256 balance = bank.getVaultBalance(user);
        
        // Sacar
        vm.prank(user);
        bank.withdraw(balance);
        
        // Verificar que recebeu USDC
        assertEq(IERC20(USDC).balanceOf(user), balance);
    }
}
```

---

## 7. Checklist de Implementação

### Fase 1: Correções Críticas

- [ ] **R1: Proteção de Slippage**
  - [ ] Adicionar parâmetro `minUsdcOut`
  - [ ] Implementar validação contra oracle
  - [ ] Adicionar função `calculateMinUsdcOut`
  - [ ] Adicionar eventos de slippage
  - [ ] Testes: aceitável, excessivo, fuzzing

- [ ] **R2: Validação de Oracle**
  - [ ] Implementar todas as validações
  - [ ] Adicionar constantes de limites
  - [ ] Adicionar função `checkOracleHealth`
  - [ ] Testes: stale, zero, negativo, out of bounds

- [ ] **R3: Whitelist de Tokens**
  - [ ] Criar mapping `allowedTokens`
  - [ ] Implementar `setTokenAllowed`
  - [ ] Detectar fee-on-transfer
  - [ ] Testes: whitelisted, não-whitelisted, fee-on-transfer

- [ ] **R4: Funções de Emergência**
  - [ ] Herdar `Pausable`
  - [ ] Implementar `pause/unpause`
  - [ ] Implementar `emergencyWithdraw` com timelock
  - [ ] Adicionar `whenNotPaused` em funções críticas
  - [ ] Testes: pause, unpause, timelock

- [ ] **R5: Usar Saldo Real**
  - [ ] Modificar verificação de bank cap
  - [ ] Adicionar `reconcileTotalDeposited`
  - [ ] Testes: transferência direta, reconciliação

### Fase 2: Testes Extensivos

- [ ] **Testes Unitários**
  - [ ] Cobertura > 95%
  - [ ] Todos os edge cases
  - [ ] Todos os reverts

- [ ] **Testes de Integração**
  - [ ] Fork de mainnet
  - [ ] Contratos reais
  - [ ] Múltiplos usuários

- [ ] **Fuzzing**
  - [ ] Invariantes com Foundry
  - [ ] Handler para operações
  - [ ] 10000+ runs

- [ ] **Echidna/Medusa**
  - [ ] Todos os invariantes
  - [ ] Configuração otimizada
  - [ ] CI/CD integration

### Fase 3: Documentação

- [ ] NatSpec completo
- [ ] Diagramas de fluxo
- [ ] Guia de integração
- [ ] Plano de resposta a incidentes

---

**Fim do Documento**
