# ✦ Trilhas da Madu

> a personal space for learning, organizing and keeping track of the journey.

Um ambiente pessoal de estudos desenvolvido para transformar planos de aprendizado em uma rotina mais organizada, visual e consistente.

O projeto reúne trilhas de estudo, planejamento de sessões, acompanhamento de progresso e ferramentas de revisão em uma única interface — como uma pequena área de trabalho dedicada ao aprendizado.

---

### `$ whoami`

**Trilhas da Madu** é um study workspace criado para organizar minha jornada de aprendizado em tecnologia ao longo de 2027.

A proposta é ir além de uma lista de conteúdos: cada trilha se conecta ao planejamento diário, às sessões de estudo e ao registro do que foi aprendido.

A interface combina a estrutura de um desktop com elementos de scrapbook, calendário e study journal, criando um espaço funcional sem abrir mão da experiência visual.

### `$ features`

| Área | Descrição |
|---|---|
| **Study paths** | Trilhas independentes, organizadas por módulos, conteúdos e checkpoints. |
| **Calendar** | Planejamento mensal e semanal das sessões, com reorganização da programação. |
| **Today** | Visão diária das atividades, considerando energia e prioridades. |
| **Focus sessions** | Sessões guiadas de aproximadamente 40 minutos, divididas em seis etapas. |
| **Spaced repetition** | Cartões de revisão com agendamento de 1 dia, 1 semana e 1 mês. |
| **Study journal** | Registro das sessões, reflexões e aprendizados. |
| **Knowledge notebook** | Caderno de dúvidas, anotações e questões pendentes. |
| **Mistake log** | Registro de erros, causas e soluções encontradas. |
| **Year planning** | Organização dos objetivos e métodos de estudo por bimestre. |
| **Achievement collection** | Coleção de adesivos que representa habilidades e conquistas. |

### `$ study_paths`

As trilhas são carregadas a partir de arquivos JSON, permitindo manter o conteúdo separado da interface.

- **Work 2027** — estudos relacionados à infraestrutura e à reestruturação de servidores.
- **90DaysOfDevOps** — acompanhamento prático dos desafios da jornada DevOps.
- **DevOps** — trilha principal de formação, preparada para receber seu conteúdo.

### `$ architecture`

O projeto utiliza uma estrutura estática e leve, sem framework ou processo de compilação.

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Layout, identidade visual e responsividade |
| JavaScript | Interações, estado e funcionalidades |
| JSON | Organização e carregamento das trilhas |
| LocalStorage | Persistência de dados no navegador |
| GitHub Gist API | Sincronização entre dispositivos |
| WOFF2 | Fontes hospedadas localmente |

**Estrutura do projeto**

```text
madu-sudy/
│
├── index.html
│
├── trilhas/
│   ├── index.json
│   ├── work.json
│   └── 90days.json
│
├── fonts/
│   ├── inter-latin-wght-normal.woff2
│   ├── newsreader-latin-opsz-normal.woff2
│   └── newsreader-latin-opsz-italic.woff2
│
└── README.md
```

### `$ sync`

O progresso pode ser sincronizado entre diferentes dispositivos utilizando o GitHub Gist.

A conexão utiliza um token pessoal com permissão de acesso a Gists. O token é armazenado localmente no navegador de cada dispositivo, e os dados sincronizados ficam em um Gist secreto.

**Primeira configuração:**

1. Gerar um token do GitHub com permissão somente para Gists.
2. Abrir o indicador de sincronização no menu superior.
3. Conectar o dispositivo utilizando o token.
4. Repetir a configuração nos demais dispositivos.

Para interromper a conexão, utilize a opção **Desconectar este aparelho** ou revogue o token no GitHub.

> Nota: um Gist secreto não equivale a armazenamento privado com controle de acesso. Evite guardar informações sensíveis nos dados sincronizados.

### `$ run`

Como a aplicação é estática, não é necessário instalar dependências ou executar
