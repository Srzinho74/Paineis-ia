# Auditoria cruzada da memória — Painel Equipe IAs Executor

Criado em 28/12/2026 a pedido do Marcelo. Objetivo: um agente analisando o erro do outro, para o Srzinho não repetir erro nem confundir contexto sem o Marcelo perceber.

## Como funciona

1. O Srzinho prepara um resumo do que acha que sabe: regras vigentes, pendências, decisões recentes e prazos. Sem dado pessoal sensível além do necessário e nunca com valor de segredo, senha, token ou credencial.
2. Marcelo cola o prompt abaixo no Painel Equipe IAs Executor, com o resumo anexado.
3. ChatGPT, Gemini e DeepSeek analisam de forma independente. O Srzinho, como Mestre, audita o consenso antes de entregar.
4. Nada muda na memória sem aprovação do Marcelo, item a item. Antes de qualquer alteração, backup do arquivo afetado.

## As três caixas

- **Vale**: continua verdadeiro e útil, manter.
- **Venceu**: já foi verdade, o prazo passou ou a pendência resolveu. Propor arquivar ou remover, com data.
- **Errado**: nunca foi verdade, foi dedução registrada como fato, ou conflita com correção posterior do Marcelo. Propor correção mostrando a fonte.

## Caçada a contradições

- Regra que briga com outra regra vigente.
- Pendência que já foi resolvida e continua aberta.
- Prazo vencido tratado como futuro.
- Dedução do Srzinho registrada como se o Marcelo tivesse dito.
- Erro repetido: correção que o Marcelo já fez e voltou a acontecer.
- Regra antiga empilhada em vez de substituída.

## Prompt para copiar e colar no Painel

```
Equipe, missão de auditoria cruzada da memória do Srzinho, assistente do Marcelo.

Vou colar abaixo o resumo que o Srzinho preparou do que ele acha que sabe: regras, pendências, decisões e prazos.

Cada IA analisa de forma independente e procura:
1. Contradições entre regras ou entre regra e pendência.
2. Itens vencidos tratados como atuais.
3. Deduções registradas como fato.
4. Erros que parecem repetidos ou correções que não pegaram.
5. Regras duplicadas ou empilhadas que deveriam ser uma só.

Classifiquem cada achado numa das três caixas: VALE, VENCEU ou ERRADO.
Para cada achado, digam: o trecho, o problema, a evidência dentro do próprio resumo e a correção sugerida em uma frase.
Não inventem fato sobre o Marcelo que não esteja no resumo. Se faltar informação, marquem como "perguntar ao Marcelo".
Nada será alterado sem aprovação dele, item a item. Vocês só apontam, quem decide é ele.
Srzinho, como Mestre, audita o consenso no fim: descarta achado fraco, mantém só o que tem evidência e entrega a lista numerada para aprovação.

RESUMO DO SRZINHO:
[colar aqui]
```

## Depois da auditoria

1. Srzinho entrega a lista numerada, separada nas três caixas.
2. Marcelo aprova, rejeita ou corrige item a item.
3. Antes de alterar qualquer arquivo de memória, backup datado.
4. Alteração só do item aprovado, mostrando antes e depois.
5. Registrar a data da auditoria e o que mudou, para a próxima comparar.

## Regras fixas desta auditoria

- Resumo sem segredo: nunca senha, token, código, dado financeiro detalhado ou dado de cliente.
- Equipe aponta, Marcelo decide, Srzinho executa só o aprovado.
- Memória apagada não tem lixeira recuperável: backup antes é obrigatório, não opcional.
- Nunca usar "Redefinir Muse" como faxina.
- Lembrete mensal é só lembrete: nenhuma mudança automática.
