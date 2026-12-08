# SupportDesk

Aplicação web para gerenciamento de chamados de suporte técnico, desenvolvida com Svelte e JavaScript.

O SupportDesk simula uma ferramenta utilizada por equipes de TI para centralizar solicitações, organizar atendimentos e acompanhar o andamento de problemas técnicos.

## Funcionalidades

- Cadastro de chamados com título, descrição, categoria e prioridade.
- Listagem dos chamados cadastrados.
- Pesquisa de chamados pelo título.
- Alteração de status: Aberto, Em andamento e Concluído.
- Exclusão de chamados com confirmação.
- Dashboard com indicadores atualizados automaticamente.
- Interface responsiva.

## Tecnologias

- Svelte
- JavaScript
- HTML5
- CSS3
- Vite

## Conceitos praticados

Durante o desenvolvimento, foram trabalhados:

- Gerenciamento de estado reativo com `$state`.
- Valores derivados com `$derived`.
- Renderização dinâmica de listas e condições.
- Eventos e vinculação de dados em formulários.
- Manipulação de arrays e atualização de informações na interface.
- Organização e estilização de componentes.

## Executar localmente

**1.** Clone o repositório:

```bash
git clone https://github.com/MauroMSC/SupportDesk.git
```

**2.** Acesse a pasta:

```bash
cd SupportDesk
```

**3.** Instale as dependências:

```bash
npm install
```

**4.** Inicie o servidor:

```bash
npm run dev
```

**5.** Acesse o endereço local exibido no terminal.

## Observações

Este projeto é uma aplicação front-end desenvolvida para fins de estudo e portfólio.

Os chamados são armazenados temporariamente no estado da aplicação. Não há integração com banco de dados ou persistência dos registros após recarregar a página.

## Autor

**Mauro Souza**

- GitHub: [MauroMSC](https://github.com/MauroMSC)
- Projeto: [SupportDesk](https://github.com/MauroMSC/SupportDesk)
