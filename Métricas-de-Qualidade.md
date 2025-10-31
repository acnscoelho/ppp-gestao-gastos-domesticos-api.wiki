As métricas a seguir são utilizadas para acompanhar a qualidade do produto e do processo de testes.

---

## a) Severidade e Prioridade

| Classificação | Descrição | Exemplo | Ação Esperada |
|----------------|------------|----------|----------------|
| **Alta** | Impacta completamente o sistema; bloqueia o uso de uma funcionalidade principal. | Erro ao fazer login. | Corrigir imediatamente. |
| **Média** | Há alternativa ou contorno possível; impacto moderado. | Erro ao gerar relatório alternativo. | Corrigir em até 3 dias. |
| **Baixa** | Impacto visual, cosmético ou de usabilidade. | Alinhamento incorreto de um botão. | Corrigir quando possível. |

> ⚠️ **Atenção:** monitore casos com **Alta Severidade e Baixa Prioridade** — isso precisa ser discutido com o time para alinhamento de risco e impacto.

---

## b) Bugs Vazados

| Indicador | Descrição |
|------------|------------|
| **Defeito Vazado** | Um defeito encontrado após a fase de testes. |
| **Não Vazado** | Defeito identificado e corrigido dentro da mesma Sprint. |

**Regras de identificação:**
- Se o defeito foi encontrado e corrigido na mesma sprint → **não é vazado**  
- Se chegou até produção → **é vazado**  

**Ações:**
- Analise a causa-raiz de cada defeito vazado  
- Crie ações preventivas (melhoria de testes, critérios de aceite, dados de teste, etc.)

---

## c) Idade dos Defeitos

| Métrica | Descrição |
|----------|------------|
| **Defeito Ativo** | Defeito aberto ainda não corrigido. |
| **Idade do Defeito** | Tempo entre a data de abertura e fechamento. |

**Como analisar:**
- Liste defeitos por data de abertura  
- Identifique os que estão há mais tempo abertos  
- Avalie necessidade de **repriorização** dos mais antigos  

> Exemplo:  
> 10 defeitos abertos, 4 com mais de 7 dias → revisar com o time na daily.

---

## d) Cobertura da Automação

| Indicador | Descrição | Exemplo |
|------------|------------|----------|
| **Casos Planejados** | Total de casos de teste candidatos à automação | 100 |
| **Casos Automatizados** | Casos já implementados em scripts | 60 |
| **Cobertura de Automação** | (Automatizados ÷ Planejados) × 100 | **60%** |

**Objetivo:** aumentar a cobertura gradualmente sem comprometer a qualidade dos testes.  
**Importante:** priorize automação de cenários críticos e repetitivos.

---

## e) Testes Flaky

| Indicador | Descrição |
|------------|------------|
| **Teste Flaky** | Teste que ora passa, ora falha, sem alteração no código. |

**Ações recomendadas:**
- Monitorar falhas inconsistentes em pipelines  
- Identificar causas (instabilidade de ambiente, tempo, dependência externa)  
- Corrigir ou remover testes instáveis  
- Meta: **reduzir para zero** testes flaky.

---

## Monitoramento e Melhoria Contínua

Essas métricas devem ser revisadas a cada sprint, junto com o time, para:
- Identificar gargalos de qualidade;
- Priorizar correções;
- Melhorar continuamente o processo de teste.
