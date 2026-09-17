# Sumário

- [Visão Geral](#visão-geral)
- [Stack](#stack)
- [Por que essas tecnologias?](#por-que-essas-tecnologias)
- [PostgreSQL](#postgresql-banco-principal)
- [SQLite](#sqlite-persistência-local)
- [Modelagem do Domínio](#modelagem-do-domínio)
- [Entidades Principais](#entidades-principais)
  - [User](#user)
  - [EmergencyContact](#emergencycontact)
  - [ProfessionalPatient](#professionalpatient)
  - [DiaryEntry](#diaryentry)
  - [MoodLog](#moodlog)
  - [GoodPractice](#goodpractice)
  - [GoodPracticeLog](#goodpracticelog)
  - [Activity](#activity)
  - [ActivitySession](#activitysession)
  - [BreathActivity](#breathactivity)
  - [MeditationActivity](#meditationactivity)
  - [SelfRegulationActivity](#selfregulationactivity)
  - [SelfRegulationSession](#selfregulationsession)
  - [Achievements](#achievements)
  - [AchievementLog](#achievementlog)
  - [DailyMessage](#dailymessage)
- [Relacionamentos Principais](#relacionamentos-principais)
- [Estratégia de Persistência](#estratégia-de-persistência)
- [Métodos de Execução](#métodos-de-execução)
- [Diagrama da Base](#diagrama-da-base)
- [O que foi implementado](#o-que-foi-implementado)
- [Referências](#referências)

---

# Visão Geral

A camada de persistência do projeto **Silpo** foi estruturada utilizando uma arquitetura relacional baseada em **PostgreSQL** como banco de dados principal e **SQLite** como mecanismo de persistência local para o aplicativo mobile.

O projeto possui como principal objetivo auxiliar e motivar pessoas com **Agorafobia**, além de usuários no espectro da ansiedade e com dificuldades sociais.

A base de dados foi projetada para sustentar os principais fluxos da aplicação:

- cadastro e onboarding de usuários
- personalização da experiência
- acompanhamento da jornada do usuário
- registros emocionais
- journaling e anotações
- sugestões e práticas de bem-estar
- exercícios e atividades
- contatos de apoio
- relacionamento entre profissionais e pacientes
- acompanhamento de conquistas
- histórico de utilização das funcionalidades
- administração de conteúdos
- geração futura de dados estatísticos para o painel administrativo

Dentro da arquitetura do projeto, o banco de dados não atua apenas como um repositório de informações. Ele é responsável por registrar a evolução e a jornada individual de cada usuário ao longo da utilização da aplicação.

A modelagem foi organizada de forma a separar dois conceitos importantes:

1. **Dados de conteúdo:** práticas, atividades, exercícios, mensagens e conquistas disponibilizadas pela aplicação.
2. **Dados da jornada do usuário:** registros de humor, diário, práticas realizadas, atividades executadas e conquistas obtidas.

Essa separação permite que o conteúdo administrativo seja gerenciado independentemente do histórico individual de cada usuário.

---

# ⚙️ Stack

| Tecnologia | Uso no projeto |
|------------|----------------|
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) | Banco de dados relacional principal da aplicação |
| ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white) | Persistência local do aplicativo mobile e suporte ao funcionamento offline |
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Linguagem utilizada na camada de backend |
| ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) | Framework responsável pela API e comunicação com a camada de dados |
| ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) | Execução e isolamento do ambiente de desenvolvimento |

---

# Por que essas tecnologias?

## PostgreSQL (Banco Principal)

O **PostgreSQL** foi escolhido como banco de dados principal do projeto por se tratar de um sistema de gerenciamento de banco de dados relacional robusto e adequado para o domínio do Silpo.

A aplicação possui diversas entidades com relacionamentos claros e bem definidos, como:

- usuários e contatos de emergência
- usuários e registros de humor
- usuários e entradas de diário
- usuários e práticas realizadas
- usuários e atividades executadas
- usuários e conquistas obtidas
- atividades e seus tipos específicos

Um modelo relacional permite representar esses relacionamentos por meio de chaves primárias e estrangeiras, garantindo maior consistência e integridade dos dados.

O PostgreSQL também permite estruturar consultas futuras para o painel administrativo, como:

- atividades mais realizadas
- práticas mais utilizadas
- quantidade de usuários ativos
- distribuição de usuários por gênero
- conquistas mais obtidas
- frequência de utilização das atividades
- evolução de utilização da aplicação ao longo do tempo

A estrutura relacional facilita esse tipo de análise sem a necessidade de duplicar informações.

---

## SQLite (Persistência Local)

O **SQLite** é utilizado como banco de dados local do aplicativo mobile.

Essa escolha está diretamente relacionada ao contexto do público-alvo da aplicação.

Como o Silpo possui funcionalidades voltadas à utilização imediata, é importante que o usuário consiga acessar determinados recursos e registrar informações mesmo quando não possui conexão com a internet.

O banco local permite armazenar temporariamente informações como:

- dados necessários para utilização offline
- conteúdo previamente sincronizado
- registros criados durante períodos sem conexão
- dados de exercícios e atividades disponíveis no dispositivo

Quando a conexão for restabelecida, a aplicação poderá realizar a sincronização entre a base local e o servidor.

A utilização do SQLite permite, portanto, reduzir a dependência de conexão constante com a internet.

---


## Diagrama do Banco Online


<img width="2167" height="1402" alt="SILPO V2" src="https://github.com/user-attachments/assets/67824166-96c5-4ad4-95d9-3fb8d922f6af" />

---

# ⚒️ Modelagem do Domínio

A modelagem da base foi organizada em grupos de entidades que representam os principais conceitos do domínio do projeto.

## Principais grupos

### Usuários e apoio

Responsáveis pela identidade do usuário e sua rede de apoio.

- `User`
- `EmergencyContact`
- `ProfessionalPatient`

### Jornada e registros pessoais

Responsáveis pelo acompanhamento da evolução e dos registros individuais.

- `MoodLog`
- `DiaryEntry`

### Práticas e hábitos

Responsáveis pelas sugestões e pelo histórico de práticas realizadas.

- `GoodPractice`
- `GoodPracticeLog`

### Atividades e exercícios

Responsáveis pelos exercícios disponibilizados e pelo registro de sua utilização.

- `Activity`
- `BreathActivity`
- `MeditationActivity`
- `SelfRegulationActivity`
- `ActivitySession`
- `SelfRegulationSession`

### Conquistas

Responsáveis por armazenar as conquistas disponíveis e as conquistas obtidas pelos usuários.

- `Achievements`
- `AchievementLog`

### Conteúdo complementar

- `DailyMessage`

---

# Entidades Principais

## `User`

Entidade central da aplicação.

Armazena os dados necessários para identificação, autenticação, personalização e controle do ciclo de utilização da aplicação.

### Campos principais

- `id`
- `full_name`
- `gender`
- `birth_date`
- `email`
- `password`
- `phone_number`
- `role`
- `plan_end_date`
- `enabled`
- `created_at`
- `onboarding_completed`
- `deleted_at`

O campo `role` permite diferenciar os diferentes tipos de usuários da aplicação, como usuários comuns, profissionais e administradores.

O campo `onboarding_completed` indica se o usuário concluiu o processo inicial de configuração e personalização.

O `User` possui relacionamento com diversas entidades do domínio, tornando-se o principal ponto de conexão entre os dados da jornada individual.

---

## `EmergencyContact`

Responsável por armazenar contatos de apoio associados ao usuário.

Esses contatos representam pessoas ou meios que podem servir como apoio imediato ao usuário em momentos de necessidade.

### Campos principais

- `id`
- `user_id`
- `full_name`
- `nickname`
- `image_url`
- `phone_number`
- `enabled`
- `created_at`
- `deleted_at`

Um usuário pode possuir múltiplos contatos de emergência.

---

## `ProfessionalPatient`

Responsável por representar o relacionamento entre um profissional e um paciente.

Essa estrutura permite que um usuário identificado como profissional possua vínculos com outros usuários na condição de pacientes.

### Campos principais

- `id`
- `professional_id`
- `patient_id`
- `linked_at`

Essa entidade funciona como uma tabela associativa para representar o vínculo entre os dois usuários.

---

## `DiaryEntry`

Responsável pelos registros de journaling do usuário.

Permite que o usuário registre anotações e reflexões pessoais, podendo associar o registro ao seu estado emocional.

### Campos principais

- `id`
- `user_id`
- `mood_log_id`
- `note`
- `image_url`
- `enabled`
- `created_at`
- `deleted_at`

Uma entrada de diário pertence a um usuário.

O relacionamento com `MoodLog` permite vincular a anotação ao registro emocional correspondente.

---

## `MoodLog`

Responsável pelo histórico emocional do usuário.

Cada registro representa um momento da jornada do usuário, permitindo acompanhar seus estados emocionais ao longo do tempo.

### Campos principais

- `id`
- `user_id`
- `posted_at`

O relacionamento com o usuário permite construir futuramente uma linha do tempo emocional e realizar análises sobre a jornada individual.

---

## `GoodPractice`

Armazena as práticas de bem-estar disponibilizadas pela aplicação.

Essas práticas representam sugestões que podem ser apresentadas aos usuários para auxiliar na construção de hábitos positivos.

### Campos principais

- `id`
- `title`
- `description`
- `enabled`
- `created_at`
- `deleted_at`

As práticas podem ser criadas, atualizadas ou desativadas por meio da área administrativa.

---

## `GoodPracticeLog`

Responsável por registrar que uma determinada prática foi realizada pelo usuário.

### Campos principais

- `id`
- `user_id`
- `good_practice_id`
- `posted_at`

Essa separação entre `GoodPractice` e `GoodPracticeLog` evita a duplicação do conteúdo da prática.

A entidade `GoodPractice` representa o conteúdo disponível, enquanto `GoodPracticeLog` representa a utilização individual.

---

## `Activity`

Entidade base para as atividades e exercícios disponibilizados pela aplicação.

Ela concentra os atributos comuns entre os diferentes tipos de atividade.

### Campos principais

- `id`
- `name`
- `max_duration_seconds`
- `enabled`
- `created_at`
- `deleted_at`

As atividades específicas possuem entidades complementares responsáveis por armazenar seus parâmetros particulares.

---

## `ActivitySession`

Responsável por registrar as sessões realizadas pelos usuários.

### Campos principais

- `id`
- `user_id`
- `activity_id`
- `posted_at`
- `time_spent_seconds`

Essa entidade permite registrar:

- qual usuário realizou a atividade
- qual atividade foi executada
- quando ocorreu
- quanto tempo foi utilizado

Essas informações podem alimentar futuramente o painel administrativo e o histórico da jornada do usuário.

---

## `BreathActivity`

Representa uma atividade específica de respiração guiada.

### Campos principais

- `id`
- `inhale_seconds`
- `hold_seconds`
- `exhale_seconds`
- `repeat_count`

Os campos permitem configurar o ciclo de respiração.

---

## `MeditationActivity`

Representa uma atividade de meditação.

### Campos principais

- `id`
- `audio_url`

O conteúdo principal da atividade é representado pelo arquivo de áudio associado.

---

## `SelfRegulationActivity`

Representa uma atividade de autorregulação.

### Campos principais

- `id`
- `bubble_spawn_interval_ms`

O campo configura o intervalo utilizado para o surgimento dos elementos da atividade.

---

## `SelfRegulationSession`

Responsável por armazenar informações específicas das sessões de autorregulação.

### Campos principais

- `id`
- `activity_log_id`
- `bubbles_exploded`

Essa entidade complementa a `ActivitySession`, armazenando métricas específicas que não se aplicam a todos os tipos de exercício.

---

## `Achievements`

Armazena as conquistas disponíveis na aplicação.

### Campos principais

- `id`
- `image_url`
- `name`
- `description`
- `enabled`
- `created_at`
- `deleted_at`

As conquistas representam objetivos ou marcos que podem ser obtidos pelo usuário durante sua jornada.

---

## `AchievementLog`

Registra quando uma conquista foi obtida por um usuário.

### Campos principais

- `id`
- `user_id`
- `achievement_id`
- `achieved_at`

A separação entre `Achievements` e `AchievementLog` permite que a mesma conquista seja disponibilizada para múltiplos usuários.

---

## `DailyMessage`

Armazena as mensagens exibidas diariamente pela aplicação.

### Campos principais

- `id`
- `message`
- `last_shown`
- `repeat_count`
- `created_at`
- `deleted_at`

Essa entidade permite controlar o conteúdo das mensagens e registrar informações relacionadas à sua exibição.

---

# Relacionamentos Principais

A modelagem utiliza relacionamentos para separar o conteúdo administrativo da experiência individual de cada usuário.

## `User` → `EmergencyContact`

Um usuário pode possuir vários contatos de emergência.

Cada contato pertence a apenas um usuário.

---

## `User` → `DiaryEntry`

Um usuário pode criar diversas entradas de diário.

Cada entrada pertence a um único usuário.

---

## `User` → `MoodLog`

Um usuário pode possuir diversos registros emocionais ao longo de sua jornada.

---

## `User` → `GoodPracticeLog`

Um usuário pode realizar diversas práticas.

Cada registro representa uma ocorrência individual.

---

## `GoodPractice` → `GoodPracticeLog`

Uma prática pode ser realizada por diversos usuários e diversas vezes.

---

## `User` → `ActivitySession`

Um usuário pode realizar diversas sessões de atividades.

---

## `Activity` → `ActivitySession`

Uma atividade pode ser executada diversas vezes por diferentes usuários.

---

## `Activity` → Atividades específicas

As entidades:

- `BreathActivity`
- `MeditationActivity`
- `SelfRegulationActivity`

representam configurações específicas de uma atividade.

A `Activity` concentra os atributos comuns e as entidades específicas armazenam os parâmetros particulares de cada tipo.

---

## `ActivitySession` → `SelfRegulationSession`

Uma sessão de autorregulação pode possuir informações específicas, como a quantidade de bolhas estouradas.

---

## `User` → `AchievementLog`

Um usuário pode obter diversas conquistas.

---

## `Achievements` → `AchievementLog`

Uma mesma conquista pode ser obtida por diversos usuários.

---

# Estratégia de Persistência

A persistência foi pensada para separar dados administrativos dos registros históricos dos usuários.

## Conteúdo administrativo

Representa informações que podem ser utilizadas por diversos usuários.

Exemplos:

- práticas
- atividades
- exercícios
- mensagens
- conquistas

Essas informações são gerenciadas principalmente pela camada administrativa.

---

## Dados históricos

Representam eventos individuais da jornada.

Exemplos:

- registros emocionais
- entradas de diário
- práticas realizadas
- sessões de atividades
- conquistas obtidas

Esses dados são associados ao usuário e permitem a construção do histórico de utilização da aplicação.

---

## Soft Delete

Parte das entidades possui o campo:

```text
deleted_at
