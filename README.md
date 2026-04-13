# Miniguia de Estudos com NotebookLM: Fundamentos de Seguranca da Informacao

## Contexto do desafio

Este repositorio foi criado como entrega de um desafio pratico da DIO com foco no uso da IA como ferramenta de aprendizagem ativa. A proposta consiste em montar um caderno tematico no NotebookLM a partir de fontes abertas, elaborar perguntas estrategicas, testar variacoes de prompts e consolidar o aprendizado em um miniguia de estudos.

O tema escolhido foi `Fundamentos de Seguranca da Informacao`, por ser uma base importante para quem deseja atuar com desenvolvimento seguro, infraestrutura, suporte, analise de riscos ou governanca de TI.

## Objetivos de estudo

- Compreender os pilares da seguranca da informacao e sua aplicacao pratica.
- Identificar boas praticas iniciais para protecao de dados, contas, sistemas e redes.
- Entender conceitos como autenticacao, autorizacao, criptografia, vulnerabilidade, risco e resposta a incidentes.
- Reconhecer a importancia de principios como menor privilegio, defesa em profundidade e seguranca por padrao.
- Criar prompts reutilizaveis para futuras revisoes no NotebookLM.

## Estrutura do caderno tematico no NotebookLM

O caderno foi pensado para responder a tres perguntas centrais:

1. O que e seguranca da informacao e por que ela importa?
2. Quais sao os conceitos fundamentais que aparecem com mais frequencia na pratica?
3. Como transformar teoria em acoes concretas de protecao no dia a dia?

## Curadoria de fontes

As fontes abaixo sao abertas e podem ser utilizadas no NotebookLM como base textual do estudo.

1. `NIST - Cybersecurity Basics`
   Link: [https://www.nist.gov/itl/smallbusinesscyber/cybersecurity-basics](https://www.nist.gov/itl/smallbusinesscyber/cybersecurity-basics)
   Motivo da escolha: apresenta fundamentos de ciberseguranca em linguagem acessivel, com foco em higiene basica de seguranca.

2. `NISTIR 7621 Rev. 1 - Small Business Information Security: The Fundamentals`
   Link: [https://www.nist.gov/publications/small-business-information-security-fundamentals](https://www.nist.gov/publications/small-business-information-security-fundamentals)
   Motivo da escolha: documento tecnico introdutorio que organiza as principais praticas de seguranca da informacao de forma estruturada.

3. `CISA - Cyber Essentials`
   Link: [https://www.cisa.gov/resources-tools/resources/cyber-essentials](https://www.cisa.gov/resources-tools/resources/cyber-essentials)
   Motivo da escolha: mostra prioridades praticas para construir uma cultura minima de prontidao em seguranca.

4. `OWASP Developer Guide - Principles of Security`
   Link: [https://devguide.owasp.org/en/02-foundations/03-security-principles/](https://devguide.owasp.org/en/02-foundations/03-security-principles/)
   Motivo da escolha: aprofunda principios essenciais usados em software seguro, como fail safe, least privilege e security by design.

5. `OWASP Top 10 2021`
   Link: [https://owasp.org/Top10/2021/pt-BR/](https://owasp.org/Top10/2021/pt-BR/)
   Motivo da escolha: conecta fundamentos teoricos com riscos reais e recorrentes em aplicacoes web.

## Engenharia de prompts

Nesta etapa, o objetivo foi transformar leitura passiva em investigacao ativa, usando o NotebookLM para comparar conceitos, resumir ideias e localizar relacoes entre as fontes.

### Prompt 1: visao geral do tema

```text
Explique os fundamentos de seguranca da informacao com linguagem simples, como se eu estivesse iniciando na area de tecnologia. Organize a resposta em topicos e cite quais fontes do material sustentam cada ponto.
```

Resultado:
O NotebookLM conseguiu gerar uma boa introducao, destacando confidencialidade, integridade e disponibilidade. A resposta foi util para abrir o tema, mas inicialmente ficou generica.

Ajuste realizado:

```text
Explique os fundamentos de seguranca da informacao com foco em aplicacao pratica para pequenas empresas e sistemas web. Traga exemplos reais e cite as fontes utilizadas em cada secao.
```

Melhoria percebida:
O retorno ficou mais contextualizado e conectado com cenarios reais.

### Prompt 2: comparacao entre conceitos

```text
Compare autenticacao, autorizacao e criptografia. Explique a funcao de cada conceito, diferencas, exemplos de uso e erros comuns de entendimento.
```

Resultado:
A resposta ajudou a evitar confusoes entre controle de acesso e protecao de dados.

Ponto forte:
Foi um dos prompts mais uteis para construcao do glossario.

### Prompt 3: extraindo boas praticas

```text
Liste as principais boas praticas introdutorias de seguranca da informacao presentes nas fontes enviadas. Organize por prioridade de implementacao e impacto.
```

Resultado:
O NotebookLM retornou itens como MFA, senhas fortes, backup, atualizacoes, treinamento de usuarios e revisao de acessos.

Problema encontrado:
Algumas recomendacoes vieram sem separar claramente boas praticas organizacionais de boas praticas tecnicas.

Refinamento:

```text
Separe as boas praticas em tres grupos: pessoas, processos e tecnologia. Para cada item, explique por que ele reduz riscos.
```

### Prompt 4: principios de seguranca

```text
Resuma os principios de seguranca presentes nas fontes, especialmente menor privilegio, defesa em profundidade, seguranca por padrao e falha segura. Explique cada um com um exemplo pratico.
```

Resultado:
Esse prompt foi importante para ligar teoria de seguranca com decisoes de arquitetura e desenvolvimento.

### Prompt 5: revisao para estudo

```text
Monte um roteiro de revisao rapida sobre fundamentos de seguranca da informacao com 10 perguntas e respostas curtas baseadas exclusivamente nas fontes fornecidas.
```

Resultado:
Gerou um material reutilizavel para revisao antes de entrevistas, provas ou estudos futuros.

## Cicatrizes e troubleshooting

Durante os testes, algumas dificuldades apareceram e ajudaram a melhorar a qualidade das perguntas:

- Quando o prompt era muito amplo, a resposta vinha correta, mas superficial.
- Quando eu nao pedia referencias por secao, a resposta ficava menos rastreavel.
- Quando eu misturava muitos objetivos em uma unica pergunta, a resposta perdia foco.
- Quando eu nao especificava o publico-alvo, o texto ficava tecnico demais ou generico demais.

Licoes aprendidas:

- Pedir estrutura melhora a qualidade da resposta.
- Solicitar exemplos concretos evita abstracao excessiva.
- Limitar o escopo do prompt aumenta a precisao.
- Exigir citacao das fontes ajuda na confiabilidade do estudo.

## Miniguia de estudo

### 1. O que e seguranca da informacao

Seguranca da informacao e o conjunto de praticas, processos e tecnologias usados para proteger dados e sistemas contra acesso indevido, alteracao nao autorizada, indisponibilidade e outros impactos que comprometam o negocio ou os usuarios.

Seu objetivo nao e apenas impedir ataques, mas preservar a confiabilidade das informacoes e a continuidade das operacoes.

### 2. Pilares principais

#### Confidencialidade

Garante que somente pessoas, sistemas ou processos autorizados tenham acesso a determinada informacao.

Exemplos:

- controle de acesso por perfil
- uso de senhas fortes
- autenticacao multifator
- criptografia de dados sensiveis

#### Integridade

Garante que a informacao permaneça correta, completa e sem alteracoes indevidas ao longo do tempo.

Exemplos:

- hash de arquivos
- controle de versoes
- registros de auditoria
- validacao de entradas

#### Disponibilidade

Garante que os dados e servicos estejam acessiveis quando necessarios.

Exemplos:

- backups
- redundancia
- monitoramento
- atualizacao e manutencao preventiva

### 3. Conceitos essenciais

#### Autenticacao

Processo de verificar quem e o usuario ou sistema que tenta acessar um recurso.

Exemplo:
login com senha e codigo MFA.

#### Autorizacao

Define o que um usuario autenticado pode fazer dentro de um sistema.

Exemplo:
um usuario comum pode visualizar dados, enquanto um administrador pode alterar configuracoes.

#### Criptografia

Tecnica usada para proteger dados, tornando-os ilegiveis para quem nao possui a chave correta.

Exemplo:
uso de HTTPS em sites e armazenamento cifrado de informacoes sensiveis.

#### Vulnerabilidade

Falha ou fraqueza que pode ser explorada por uma ameaca.

Exemplo:
sistema desatualizado ou validacao insuficiente de entrada.

#### Ameaca

Evento, agente ou condicao com potencial de explorar uma vulnerabilidade.

Exemplo:
malware, phishing ou acesso indevido.

#### Risco

Combinacao entre probabilidade de um incidente ocorrer e o impacto gerado.

Exemplo:
usar senha fraca em conta administrativa aumenta a chance de invasao e o dano potencial.

### 4. Principios fundamentais de seguranca

- `Menor privilegio`: cada usuario ou processo deve ter apenas o acesso necessario para sua funcao.
- `Defesa em profundidade`: a protecao deve existir em varias camadas, e nao depender de um unico controle.
- `Seguranca por padrao`: o sistema deve nascer configurado de forma mais segura possivel.
- `Falha segura`: em caso de erro, o sistema deve permanecer em estado seguro, e nao exposto.
- `Security by design`: seguranca deve ser pensada desde o planejamento, e nao adicionada apenas no fim.

### 5. Boas praticas introdutorias

- Ativar autenticacao multifator sempre que possivel.
- Utilizar senhas fortes e, de preferencia, gerenciadores de senha.
- Aplicar atualizacoes e correcoes de seguranca sem atraso desnecessario.
- Fazer backup regular e testar restauracao.
- Revisar permissoes e acessos com frequencia.
- Treinar usuarios para reconhecer phishing e engenharia social.
- Monitorar eventos e manter registros de auditoria.
- Evitar configuracoes padrao inseguras.
- Proteger dados sensiveis em transito e em repouso.
- Planejar resposta a incidentes antes que eles acontecam.

### 6. Relacao com o desenvolvimento de software

Os fundamentos de seguranca da informacao tambem influenciam diretamente o desenvolvimento de sistemas. Isso aparece em praticas como:

- validacao de entradas
- controle de sessao
- tratamento seguro de erros
- protecao contra falhas comuns do OWASP Top 10
- uso correto de autenticacao e autorizacao
- monitoramento e rastreabilidade

## Glossario

- `CIA Triad`: modelo formado por confidencialidade, integridade e disponibilidade.
- `MFA`: autenticacao multifator, que exige mais de uma forma de verificacao.
- `Phishing`: tentativa de enganar usuarios para roubar dados ou credenciais.
- `Hash`: representacao unica de dados, usada para verificacao de integridade e armazenamento seguro de senhas quando combinada com tecnicas adequadas.
- `Criptografia`: protecao de dados por meio de transformacao matematica.
- `Controle de acesso`: mecanismo que limita quem pode acessar o que.
- `Menor privilegio`: concessao do minimo de acesso necessario.
- `Defesa em profundidade`: aplicacao de multiplas camadas de seguranca.
- `Superficie de ataque`: conjunto de pontos que podem ser explorados por um atacante.
- `Resposta a incidentes`: conjunto de acoes para detectar, conter, tratar e recuperar-se de um incidente.

## Prompts reutilizaveis

```text
Explique [conceito] de forma simples, com exemplo pratico e citando em quais fontes esse conceito aparece.
```

```text
Compare [conceito A] e [conceito B], destacando diferencas, relacoes, riscos e aplicacoes.
```

```text
Liste as principais boas praticas relacionadas a [tema], agrupando por pessoas, processos e tecnologia.
```

```text
Crie um resumo estruturado sobre [tema] em nivel iniciante, intermediario e pratico.
```

```text
Monte 10 perguntas e respostas para revisao rapida com base apenas nas fontes enviadas.
```

```text
Identifique os conceitos mais importantes sobre [tema] e gere um glossario objetivo com definicoes curtas.
```

## Conclusao

O uso do NotebookLM neste estudo mostrou que a IA pode apoiar muito mais do que resumos automaticos. Quando combinada com boas fontes e prompts bem planejados, ela se torna uma ferramenta poderosa para investigacao, revisao e organizacao do conhecimento.

Neste projeto, o tema `Fundamentos de Seguranca da Informacao` foi estudado com foco em compreensao conceitual, aplicacao pratica e reaproveitamento dos prompts para futuras revisoes.


