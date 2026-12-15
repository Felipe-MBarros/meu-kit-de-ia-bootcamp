# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

Qual é a tarefa: responder atendimentos recorrentes no ClassApp (redirecionar solicitações no canal errado e conduzir pedidos de transferência).
Por que vale a pena: reduz o tempo digitando as mesmas explicações e garante que nenhuma etapa importante (como perguntar o motivo ou explicar o prazo do histórico) seja esquecida.

### Meus Atalhos

Adaptei o modelo de escrever e melhorar textos, da pasta prompts, mudando e ajustando para os diferentes contextos.

Atalho 1:
```text
CONTEXTO
Estou escrevendo para um pai ou mãe de aluno que está enviando uma mensagem buscando atendimento, mas que enviou para o suporte errado no Classapp.

INSTRUÇÃO
Ajude a responder o conteúdo abaixo:
[cole aqui a mensagem do responsável]

OBJETIVO
Quero que a pessoa entenda que acionou o suporte errado e deve falar com o suporte correto.

FORMATO
Entregue em mensagem curta, com tom acolhedor, educado e claro.

CONTEÚDO BASE
Olá! [bom dia/boa tarde]

Para assuntos relacionados a [assunto], deve entrar em contato com o suporte [suporte correto].
```

Atalho 2:
```text
CONTEXTO
Estou escrevendo para um pai ou mãe de aluno que veio solicitar a transferência do aluno.

INSTRUÇÃO
Ajude a responder o conteúdo abaixo:
Olá venho solicitar a transferência do aluno [nome do aluno], da série [série]. motivo: [informado/não informado]

OBJETIVO
Quero que a pessoa entenda que a solicitação já foi registrada para ser feita, que ele(a) será informado(a) assim que estiver pronta e que a definitiva(histórico) tem prazo de 30 a 60 dias após a provisória. 
Divida também em duas etapas de resposta: 1ª etapa caso o motivo ainda não tenha sido informado e 2ª etapa caso o motivo já tenha sido informado e seja um motivo que pode ser reversível.

FORMATO
Entregue em mensagem no suporte classapp, com tom acolhedor, educado e claro.

CONTEÚDO BASE
Olá, [bom dia/boa tarde]!

Sua solicitação foi registrada e será feita assim que possível, [1ª etapa: perguntar o motivo], [2ª etapa: resposta para motivo reversível/resposta para motivo não reversível].

- Motivos não reversíveis: distância, mudança, aprovação em teste, ganho de bolsa, buscar cota em escola pública.
```

### Minha Delegação

```text
OBJETIVO
Atender a solicitação abaixo:
"Boa tarde
Gostaria de solicitar a transferência de [aluno] . "

CONTEXTO
Isto é uma solicitação de um cliente no suporte da secretaria da escola pelo classapp

RECURSOS
Atalho:
CONTEXTO
Estou escrevendo para um pai ou mãe de aluno que veio solicitar a transferência do aluno.

INSTRUÇÃO
Ajude a responder o conteúdo abaixo:
Olá venho solicitar a transferência do aluno [nome do aluno], da série [série]. motivo: [informado/não informado]

OBJETIVO
Quero que a pessoa entenda que a solicitação já foi registrada para ser feita, que ele(a) será informado(a) assim que estiver pronta e que a definitiva(histórico) tem prazo de 30 a 60 dias após a provisória. 
Divida também em duas etapas de resposta: 1ª etapa caso o motivo ainda não tenha sido informado e 2ª etapa caso o motivo já tenha sido informado e seja um motivo que pode ser reversível.

FORMATO
Entregue em mensagem no suporte classapp, com tom acolhedor, educado e claro.

CONTEÚDO BASE
Olá, [bom dia/boa tarde]!

Sua solicitação foi registrada e será feita assim que possível, [1ª etapa: perguntar o motivo], [2ª etapa: resposta para motivo reversível/resposta para motivo não reversível].

- Motivos não reversíveis: distância, mudança, aprovação em teste, ganho de bolsa, buscar cota em escola pública.

LIMITES
Não inventar prazos e não esquecer de perguntar o motivo.

SUCESSO
Verificar para qual cenário apresentado se adequa e pensar na resposta adaptada ao contexto.

Antes de começar, mostre como pretende realizar essa tarefa.
```

### O Plano da IA

<img width="977" height="492" alt="image" src="https://github.com/user-attachments/assets/4e4ac26f-5ae4-412a-b1ef-a13452ca38a3" />

### O Resultado

Imagem 1:
<img width="1017" height="606" alt="image" src="https://github.com/user-attachments/assets/03466a8b-a474-402b-9c3b-f1c412a80165" />

Imagem 2:
<img width="1007" height="728" alt="image" src="https://github.com/user-attachments/assets/49c9675e-e587-4ce3-aa18-7e2c74710554" />

Imagem 3:
<img width="903" height="726" alt="image" src="https://github.com/user-attachments/assets/dfc2b02d-96ef-466c-bdfb-42f775817ce7" />


### Como Foi para Você

Sinto que após a conferência, já consigo otimizar bastante meu trabalho com essa demanda de atendimentos, melhorando a praticidade e podendo atender mais chamados de forma rápida e prática no meu dia a dia.
