# Relatório de Análise de Ameaças - KipuBankV3
## Pré-Auditoria e Preparação para Mainnet

**Data:** 30 de Novembro de 2025  
**Versão do Contrato:** 3.0  
**Solidity:** ^0.8.24  
**Status:** ⚠️ **NÃO PRONTO PARA MAINNET**

---

## 📋 Sumário Executivo

O KipuBankV3 é um protocolo de vault DeFi que aceita depósitos em ETH e tokens ERC-20, convertendo-os automaticamente para USDC através do Uniswap Universal Router. Este relatório identifica **vulnerabilidades críticas**, **invariantes do protocolo**, e **vetores de ataque** que devem ser endereçados antes do lançamento na mainnet.

### Principais Achados

- 🔴 **5 Vulnerabilidades Críticas** identificadas
- 🟡 **2 Vulnerabilidades Altas** identificadas  
- 🟢 **1 Vulnerabilidade Média** identificada
- ⚠️ **Cobertura de Testes < 20%** - Insuficiente
- ❌ **6 Invariantes Críticos** não testados
- 🔴 **Proteção de Slippage Ausente** - Risco de perda de 99% dos fundos

---

## 1. Visão Geral do Protocolo

### 1.1 Arquitetura e Componentes

**Componentes Core:**
- **Contrato Principal:** `KipuBankV3.sol` - Gerencia depósitos, saques e conversões
- **Integração DEX:** Uniswap Universal Router para swaps automáticos
- **Oracle de Preços:** Chainlink ETH/USD price feed
- **Token de Armazenamento:** USDC (stablecoin)

**Dependências Externas:**
- OpenZeppelin: `AccessControl`, `ReentrancyGuard`, `SafeERC20`
- Uniswap: `IUniversalRouter`, `Commands`
- Chainlink: `AggregatorV3Interface`

### 1.2 Fluxo de Funcionamento

**Depósito:**
1. Usuário chama `depositETH()` ou `depositArbitraryToken()`
2. Contrato recebe ETH/Token
3. Aprovação automática para UniversalRouter
4. Swap automático para USDC
5. Verificação de Bank Cap
6. Atualização de `balances[user][usdc]` e `totalDeposited`
7. Emissão de evento `DepositMade`

**Saque:**
1. Usuário chama `withdraw(amount)`
2. Verificações: saldo suficiente, limite de saque
3. Atualização de `balances` e `totalDeposited`
4. Transferência de USDC para usuário
5. Emissão de evento `WithdrawalMade`

### 1.3 Papéis e Permissões

| Papel | Poderes | Riscos |
|-------|---------|--------|
| `DEFAULT_ADMIN_ROLE` | Gerenciar roles, configurações críticas | Centralização total, single point of failure |
| `BANK_MANAGER_ROLE` | Atualmente sem funções específicas | Papel não utilizado, design incompleto |
| Usuários | Depositar, sacar (dentro dos limites) | Expostos a riscos de slippage e MEV |

---

## 2. Avaliação da Maturidade do Protocolo

### 2.1 Cobertura de Testes: ⚠️ **CRÍTICO - INSUFICIENTE**

**Status Atual:**
- ✅ 1 arquivo de teste (`KipuBankV3.t.sol`)
- ✅ 2 testes básicos implementados
- ❌ Cobertura estimada: **< 20%**

**Testes Existentes:**
1. `testDeployment()` - Verifica inicialização básica
2. `testDepositETHEmitsEvent()` - Verifica emissão de evento (com mock manual)

**Testes Críticos Ausentes:**
- [ ] Depósito ETH com swap real
- [ ] Depósito de tokens arbitrários
- [ ] Múltiplos depósitos/saques sequenciais
- [ ] Bank Cap - depósito que excede limite
- [ ] Withdraw Limit - saque que excede limite
- [ ] Reentrancy attack
- [ ] Front-running em swaps
- [ ] Manipulação de oracle
- [ ] Tokens com fee-on-transfer
- [ ] Tokens com rebase
- [ ] Falha em swap
- [ ] Slippage extremo
- [ ] Fuzzing para invariantes

### 2.2 Métodos de Teste: ⚠️ **INADEQUADOS**

**Problemas:**
1. **Uso Excessivo de Mocks** - `MockUniversalRouter` não simula comportamento real
2. **Falta de Testes de Integração** - Nenhum teste com contratos reais em fork
3. **Ausência de Testes de Segurança** - Sem fuzzing, sem testes de invariantes

### 2.3 Documentação: ⚠️ **INCOMPLETA**

**Existente:**
- ✅ README.md com overview básico
- ✅ Comentários inline no código

**Ausente:**
- ❌ Especificação técnica formal
- ❌ Documentação de invariantes
- ❌ Modelo de ameaças documentado
- ❌ Guia de integração
- ❌ Documentação de emergência
- ❌ Plano de resposta a incidentes

### 2.4 Invariantes: ❌ **NÃO DOCUMENTADOS**

Nenhum invariante formalmente especificado ou testado.

---

## 3. Vetores de Ataque e Modelo de Ameaças

### 🔴 VETOR 1: Manipulação de Slippage e MEV

**Categoria:** Lógica de Negócios / Exploração Econômica  
**Severidade:** 🔴 CRÍTICA  
**Probabilidade:** ALTA

**Descrição:**
O contrato usa `amountOutMinimum = 1` em todos os swaps, permitindo slippage de até 99.99%.

**Código Vulnerável:**
```solidity
// Linha 70 - depositETH()
1  // amountOutMinimum (use oracle in production)

// Linha 133 - _swapExactInputSingle()
1 // Minimum output; adjust for slippage tolerance
```

**Cenário de Ataque - Sandwich Attack:**
1. Atacante detecta tx de depósito no mempool
2. Front-run: Compra USDC, aumenta preço
3. Tx do usuário executa com slippage extremo
4. Back-run: Vende USDC, lucra com diferença
5. Usuário recebe apenas 1 wei de USDC

**Impacto:**
- Perda Potencial: Até 99.99% do valor depositado
- Afetados: Todos os usuários que depositam

**Mitigação:**
```solidity
function depositETH(uint256 minUsdcOut) public payable nonReentrant {
    require(msg.value > 0, "Amount must be greater than zero");
    require(minUsdcOut > 0, "Must specify minimum output");
    
    // Calcular mínimo baseado em oracle + tolerância
    uint256 ethPrice = uint256(getLatestETHPrice());
    uint256 expectedUsdc = (msg.value * ethPrice) / 1e26;
    uint256 minAcceptable = (expectedUsdc * 9500) / 10000; // 5% slippage
    
    require(minUsdcOut >= minAcceptable, "Slippage too high");
    
    // Usar minUsdcOut no swap
    bytes memory swapData = abi.encode(
        address(0),
        address(usdc),
        address(this),
        true,
        msg.value,
        minUsdcOut  // Proteção real
    );
    // ...
}
```

---

### 🔴 VETOR 2: Falha na Validação de Oracle

**Categoria:** Dependência Externa / Lógica de Negócios  
**Severidade:** 🔴 CRÍTICA  
**Probabilidade:** MÉDIA

**Descrição:**
A função `getLatestETHPrice()` não valida os dados do oracle, permitindo uso de preços stale, inválidos ou manipulados.

**Código Vulnerável:**
```solidity
// Linhas 163-166
function getLatestETHPrice() public view returns (int256) {
    (, int256 price,,,) = ethUsdPriceFeed.latestRoundData();
    return price;  // Sem validações
}
```

**Problemas:**
1. Sem validação de staleness (dados desatualizados)
2. Sem validação de preço (price > 0)
3. Sem validação de round (answeredInRound)
4. Oracle nunca é usado no contrato (função não chamada)

**Cenário de Ataque - Stale Price:**
1. Oracle para de atualizar (downtime)
2. Preço real de ETH cai 30%
3. Oracle ainda reporta preço antigo (alto)
4. Atacante deposita ETH com preço inflado
5. Recebe mais USDC do que deveria

**Impacto:**
- Perda Potencial: Variável, pode drenar todo o vault
- Afetados: Todo o protocolo

**Mitigação:**
```solidity
function getLatestETHPrice() public view returns (uint256) {
    (
        uint80 roundId,
        int256 price,
        ,
        uint256 updatedAt,
        uint80 answeredInRound
    ) = ethUsdPriceFeed.latestRoundData();
    
    require(price > 0, "Invalid price");
    require(updatedAt > 0, "Invalid timestamp");
    require(answeredInRound >= roundId, "Stale price");
    require(block.timestamp - updatedAt <= 3600, "Price too old");
    require(price >= 500e8 && price <= 10000e8, "Price out of bounds");
    
    return uint256(price);
}
```

---

### 🔴 VETOR 3: Inconsistência Contábil em totalDeposited

**Categoria:** Lógica de Negócios / Invariante Quebrado  
**Severidade:** 🔴 CRÍTICA  
**Probabilidade:** MÉDIA-ALTA

**Descrição:**
A variável `totalDeposited` pode ficar inconsistente com a soma real dos saldos dos usuários.

**Problemas:**
1. USDC pode ser enviado diretamente ao contrato
2. `totalDeposited` não reflete saldo real
3. Bank cap pode ser bypassado

**Cenário de Ataque - Direct Transfer Bypass:**
1. Atacante transfere 1M USDC diretamente ao contrato
2. `totalDeposited` permanece inalterado
3. Bank cap mostra espaço disponível
4. Atacante deposita mais, excedendo cap real
5. Protocolo fica sobre-alocado

**Impacto:**
- Perda Potencial: Insolvência do protocolo
- Afetados: Todos os usuários

**Mitigação:**
```solidity
function depositETH(uint256 minUsdcOut) public payable nonReentrant {
    // ...
    // Usar saldo real em vez de totalDeposited
    uint256 currentBalance = usdc.balanceOf(address(this));
    require(currentBalance + usdcReceived <= bankCapUSD, "Bank cap exceeded");
    // ...
}

function reconcileTotalDeposited() external onlyRole(BANK_MANAGER_ROLE) {
    uint256 actualBalance = usdc.balanceOf(address(this));
    totalDeposited = actualBalance;
    emit TotalDepositedReconciled(actualBalance);
}
```

---

### 🟡 VETOR 4: Tokens Maliciosos ou Não-Standard

**Categoria:** Validação de Input / Integração Externa  
**Severidade:** 🟡 ALTA  
**Probabilidade:** MÉDIA

**Descrição:**
`depositArbitraryToken()` aceita qualquer endereço de token sem validação.

**Tokens Problemáticos:**
1. **Fee-on-Transfer** (SAFEMOON, REFLECT)
2. **Rebase** (AMPL, BASED)
3. **Blacklist** (USDC, USDT)
4. **Pausable**
5. **Maliciosos** (reentrancy em transferFrom)

**Cenário de Ataque - Fee-on-Transfer:**
1. Atacante cria token com 99% fee
2. Deposita 100 tokens
3. Contrato recebe 1 token
4. Aprova 100 tokens para router
5. Swap falha ou contabilidade fica errada

**Impacto:**
- Perda Potencial: Variável, afeta contabilidade
- Afetados: Protocolo e usuários

**Mitigação:**
```solidity
mapping(address => bool) public allowedTokens;

function depositArbitraryToken(address token, uint256 amount, uint256 minUsdcOut) 
    external 
    nonReentrant 
{
    require(amount > 0, "Amount must be greater than zero");
    require(token != address(0), "Invalid token");
    require(token != address(usdc), "Use direct USDC deposit");
    require(allowedTokens[token], "Token not whitelisted");
    
    // Detectar fee-on-transfer
    uint256 balanceBefore = IERC20(token).balanceOf(address(this));
    IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
    uint256 balanceAfter = IERC20(token).balanceOf(address(this));
    uint256 actualReceived = balanceAfter - balanceBefore;
    
    require(actualReceived == amount, "Fee-on-transfer not supported");
    // ...
}
```

---

### 🟡 VETOR 5: Falta de Função de Emergência

**Categoria:** Governança / Recuperação  
**Severidade:** 🟡 ALTA  
**Probabilidade:** BAIXA (mas impacto catastrófico)

**Descrição:**
Não há funções de pausa, emergência ou recuperação de fundos.

**Problemas:**
1. Sem pausabilidade
2. Sem recuperação de fundos
3. Sem upgrade path

**Impacto:**
- Perda Potencial: Todos os fundos
- Afetados: Todo o protocolo

**Mitigação:**
```solidity
import "@openzeppelin/contracts/security/Pausable.sol";

contract KipuBankV3 is AccessControl, ReentrancyGuard, Pausable {
    
    function pause() external onlyRole(DEFAULT_ADMIN_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(DEFAULT_ADMIN_ROLE) {
        _unpause();
    }
    
    function depositETH(uint256 minUsdcOut) 
        public 
        payable 
        nonReentrant 
        whenNotPaused 
    {
        // ...
    }
}
```

---

## 4. Especificação de Invariantes

### 4.1 Invariantes Identificados

#### 🔴 INVARIANTE 1: Conservação de Saldo

**Especificação:**
```
∀ tempo t: 
  usdc.balanceOf(KipuBankV3) >= Σ(balances[user][usdc]) para todos os users
```

**Descrição:**
O saldo de USDC do contrato deve ser sempre maior ou igual à soma de todos os saldos individuais dos usuários.

**Quando Pode Ser Violado:**
1. Bug em swap - retorna menos USDC que esperado
2. Reentrancy - saque múltiplo antes de atualização
3. Underflow em totalDeposited

**Impacto da Violação:**
- Insolvência - usuários não conseguem sacar
- Perda de fundos
- Quebra de confiança

**Validação:**
```solidity
function invariant_balanceConservation() public view returns (bool) {
    uint256 contractBalance = usdc.balanceOf(address(this));
    uint256 sumOfUserBalances = getTotalUserBalances();
    return contractBalance >= sumOfUserBalances;
}
```

---

#### 🔴 INVARIANTE 2: Consistência de totalDeposited

**Especificação:**
```
∀ tempo t:
  totalDeposited == Σ(balances[user][usdc]) para todos os users
```

**Descrição:**
A variável `totalDeposited` deve sempre ser igual à soma de todos os saldos individuais.

**Quando Pode Ser Violado:**
1. USDC enviado diretamente ao contrato
2. Bug em atualização
3. Overflow/Underflow

**Impacto da Violação:**
- Bank Cap incorreto
- Métricas erradas
- Possível insolvência

---

#### 🔴 INVARIANTE 3: Limite de Bank Cap

**Especificação:**
```
∀ tempo t:
  totalDeposited <= bankCapUSD
```

**Descrição:**
O total depositado nunca deve exceder o limite de capacidade do banco.

**Quando Pode Ser Violado:**
1. Race condition em depósitos simultâneos
2. Transferência direta de USDC
3. Overflow em totalDeposited

**Impacto da Violação:**
- Sobre-exposição ao risco
- Liquidez insuficiente
- Quebra de modelo de risco

---

#### 🟡 INVARIANTE 4: Limite de Saque Individual

**Especificação:**
```
∀ saque w:
  w.amount <= withdrawLimitUSD
```

**Descrição:**
Nenhum saque individual pode exceder o limite configurado.

**Impacto da Violação:**
- Bank run
- Vault drenado
- Outros usuários sem fundos

---

#### 🟡 INVARIANTE 5: Não-Negatividade de Saldos

**Especificação:**
```
∀ user u, ∀ tempo t:
  balances[u][usdc] >= 0
```

**Descrição:**
Nenhum usuário pode ter saldo negativo.

**Quando Pode Ser Violado:**
1. Underflow em saque (prevenido por Solidity 0.8+)
2. Reentrancy

**Impacto da Violação:**
- Criação de fundos infinitos
- Insolvência total

---

#### 🟢 INVARIANTE 6: Monotonicidade de Contadores

**Especificação:**
```
∀ tempo t1 < t2:
  depositCount(t2) >= depositCount(t1) ∧
  withdrawalCount(t2) >= withdrawalCount(t1)
```

**Descrição:**
Os contadores só podem aumentar, nunca diminuir.

**Impacto da Violação:**
- Métricas incorretas (baixo impacto)

---

### 4.2 Resumo de Invariantes

| # | Invariante | Severidade | Status | Validação Necessária |
|---|-----------|-----------|--------|---------------------|
| 1 | Conservação de Saldo | 🔴 CRÍTICO | ❌ Não testado | Fuzzing + Echidna |
| 2 | Consistência totalDeposited | 🔴 CRÍTICO | ❌ Não testado | Fuzzing + Assertions |
| 3 | Limite de Bank Cap | 🔴 CRÍTICO | ⚠️ Parcial | Race condition tests |
| 4 | Limite de Saque | 🟡 ALTO | ✅ Implementado | Fuzzing |
| 5 | Não-Negatividade | 🟡 ALTO | ✅ Protegido | Fuzzing |
| 6 | Monotonicidade | 🟢 BAIXO | ✅ Implementado | Monitoring |

---

## 5. Impacto das Violações de Invariantes

### 5.1 Matriz de Impacto

| Invariante Violado | Impacto Imediato | Recuperação |
|-------------------|------------------|-------------|
| Conservação de Saldo | Insolvência parcial | ❌ Impossível |
| Consistência totalDeposited | Métricas incorretas | ⚠️ Reconciliação |
| Limite Bank Cap | Sobre-exposição | ⚠️ Pausar depósitos |
| Limite de Saque | Bank run | ❌ Impossível |
| Não-Negatividade | Criação de fundos | ❌ Impossível |
| Monotonicidade | Métricas erradas | ✅ Fácil |

---

## 6. Recomendações

### 6.1 Críticas (Implementar Antes de Mainnet)

#### 🔴 R1: Implementar Proteção de Slippage

**Prioridade:** CRÍTICA  
**Esforço:** Médio

- Adicionar parâmetro `minUsdcOut` em funções de depósito
- Validar contra oracle com tolerância de 5%
- Rejeitar transações com slippage excessivo

#### 🔴 R2: Validar Dados do Oracle

**Prioridade:** CRÍTICA  
**Esforço:** Baixo

- Verificar staleness (< 1 hora)
- Verificar price > 0
- Verificar answeredInRound >= roundId
- Adicionar sanity checks (500-10000 USD)

#### 🔴 R3: Implementar Whitelist de Tokens

**Prioridade:** CRÍTICA  
**Esforço:** Médio

- Criar mapping de tokens permitidos
- Detectar fee-on-transfer tokens
- Rejeitar tokens não whitelisted

#### 🔴 R4: Adicionar Funções de Emergência

**Prioridade:** CRÍTICA  
**Esforço:** Médio

- Implementar Pausable
- Adicionar função de pause/unpause
- Adicionar emergencyWithdraw com timelock

#### 🔴 R5: Usar Saldo Real em Verificações

**Prioridade:** CRÍTICA  
**Esforço:** Baixo

- Usar `usdc.balanceOf(address(this))` para bank cap
- Adicionar função de reconciliação
- Manter totalDeposited apenas para métricas

---

### 6.2 Altas (Implementar Logo Após Mainnet)

#### 🟡 R6: Cobertura de Testes Completa

**Prioridade:** ALTA  
**Esforço:** Alto

**Objetivos:**
- Cobertura de linhas: > 95%
- Cobertura de branches: > 90%
- Cobertura de funções: 100%

**Testes Necessários:**
- Testes unitários para cada função
- Testes de integração com fork
- Fuzzing com Foundry
- Invariantes com Echidna/Medusa
- Edge cases e reentrancy

#### 🟡 R7: Documentação Completa

**Prioridade:** ALTA  
**Esforço:** Médio

- Especificação técnica formal
- Documentação de invariantes
- Modelo de ameaças
- Guia de integração
- Plano de resposta a incidentes

#### 🟡 R8: Multisig e Timelock

**Prioridade:** ALTA  
**Esforço:** Alto

- Usar Gnosis Safe como admin
- Implementar timelock de 2 dias
- Descentralizar controle

---

### 6.3 Médias (Melhorias Futuras)

#### 🟢 R9: Deadline Configurável

**Prioridade:** MÉDIA  
**Esforço:** Baixo

- Permitir usuário especificar deadline
- Validar deadline razoável (< 5 min)

#### 🟢 R10: Eventos Adicionais

**Prioridade:** MÉDIA  
**Esforço:** Baixo

- Adicionar eventos para todas as mudanças de estado
- Melhorar auditabilidade e monitoring

---

## 7. Conclusão e Próximos Passos

### 7.1 Avaliação de Maturidade

**Status Atual:** ⚠️ **NÃO PRONTO PARA MAINNET**

**Pontuação de Maturidade:** 3/10

| Critério | Pontuação | Comentário |
|----------|-----------|------------|
| Cobertura de Testes | 1/10 | < 20%, insuficiente |
| Segurança | 2/10 | Vulnerabilidades críticas |
| Documentação | 3/10 | Básica, incompleta |
| Invariantes | 0/10 | Não testados |
| Governança | 4/10 | Centralizado, sem timelock |
| **TOTAL** | **2/10** | **Imaturo** |

### 7.2 Roadmap para Mainnet

#### Fase 1: Correções Críticas (2-3 semanas)
- [ ] Implementar proteção de slippage
- [ ] Validar oracle
- [ ] Whitelist de tokens
- [ ] Funções de emergência
- [ ] Usar saldo real

#### Fase 2: Testes Extensivos (3-4 semanas)
- [ ] Testes unitários completos
- [ ] Testes de integração com fork
- [ ] Fuzzing
- [ ] Testes de invariantes
- [ ] Auditoria de código interna

#### Fase 3: Auditoria Externa (4-6 semanas)
- [ ] Contratar firma de auditoria
- [ ] Corrigir achados
- [ ] Re-auditoria se necessário

#### Fase 4: Preparação para Mainnet (2 semanas)
- [ ] Implementar multisig
- [ ] Configurar timelock
- [ ] Documentação final
- [ ] Plano de resposta a incidentes
- [ ] Bug bounty program

#### Fase 5: Lançamento Gradual (4-8 semanas)
- [ ] Deploy em mainnet
- [ ] Lançamento com bank cap baixo
- [ ] Monitoramento intensivo
- [ ] Aumento gradual de limites

**Tempo Total Estimado:** 15-23 semanas (4-6 meses)

### 7.3 Recomendação Final

O KipuBankV3 demonstra uma arquitetura sólida e uso adequado de bibliotecas estabelecidas (OpenZeppelin, Chainlink). No entanto, **vulnerabilidades críticas** relacionadas a slippage, validação de oracle, e falta de mecanismos de emergência tornam o protocolo **inadequado para mainnet** no estado atual.

**Recomendação:** Implementar todas as correções críticas (R1-R5) e alcançar cobertura de testes > 90% antes de considerar auditoria externa. Apenas após auditoria bem-sucedida e implementação de multisig/timelock, o protocolo deve ser considerado para mainnet.

---

**Fim do Relatório**
