
<script>
 let tickets = $state([
    {
      id: 1,
      title: 'Problema ao acessar o sistema',
      description: 'Usuário não consegue entrar.',
      category: 'Acesso',
      priority: 'Alta',
      status: 'Aberto'
    },
    {
      id: 2,
      title: 'Solicitação de novo equipamento',
      description: 'Solicitação de equipamento para o setor.',
      category: 'Hardware',
      priority: 'Média',
      status: 'Em andamento'
    },
    {
      id: 3,
      title: 'Erro na impressora',
      description: 'Impressora não está funcionando.',
      category: 'Impressão',
      priority: 'Baixa',
      status: 'Concluído'
    }
  ]);

  let showForm = $state(false);

  let search = $state('');

  let title = $state('');
  let description = $state('');
  let category = $state('Acesso');
  let priority = $state('Média');

  
  function handleSubmit(event) {
    event.preventDefault();

    const cleanTitle = title.trim();
    const cleanDescription = description.trim();

    if (!cleanTitle || !cleanDescription) {
      alert('Preencha o título e a descrição corretamente.');
      return;
    }

    const newTicket = {
      id: Date.now(),
      title: cleanTitle,
      description: cleanDescription,
      category,
      priority,
      status: 'Aberto'
    };

    tickets = [newTicket, ...tickets];

    title = '';
    description = '';
    category = 'Acesso';
    priority = 'Média';

    showForm = false;
  }

  let filteredTickets = $derived(
  tickets.filter(ticket =>
    ticket.title.toLowerCase().includes(search.toLowerCase())
  )
);

</script>

<svelte:head>
  <title>Chamados | Central de Suporte</title>
  <meta
    name="description"
    content="Sistema de gerenciamento de chamados de suporte."
  />
</svelte:head>

<div class="app">
  <aside class="sidebar">
    <div class="brand">
      <div class="brand-icon">S</div>
      <span>SupportDesk</span>
    </div>

    <nav>
      <p class="nav-label">MENU PRINCIPAL</p>
      <a href="/" class="nav-link active">Dashboard</a>
      <a href="/" class="nav-link">Todos os chamados</a>
    </nav>

    <div class="sidebar-footer">
      <div class="avatar">MS</div>
      <div>
        <strong>Administrador</strong>
        <small>Suporte técnico</small>
      </div>
    </div>
  </aside>

  <main class="main-content">
    <header class="topbar">
      <span>Painel de atendimento</span>
      <span class="user-status">● Sistema online</span>
    </header>

    <section class="content">
      <div class="page-heading">
        <div>
          <p class="eyebrow">VISÃO GERAL</p>
          <h1>Central de chamados</h1>
          <p class="subtitle">
            Acompanhe e gerencie as solicitações de suporte.
          </p>
        </div>

          <button
            class="new-ticket"
            onclick={() => showForm = true}
          >
            + Novo chamado
          </button>
        
        </div>

      <section class="stats">
        <article class="stat-card">
          <span>Total de chamados</span>
          <strong>{tickets.length}</strong>
        </article>

        <article class="stat-card">
          <span>Abertos</span>
          <strong>
            {tickets.filter(ticket => ticket.status === 'Aberto').length}
          </strong>
        </article>

        <article class="stat-card">
          <span>Em andamento</span>
          <strong>
            {tickets.filter(ticket => ticket.status === 'Em andamento').length}
          </strong>
        </article>

        <article class="stat-card">
          <span>Concluídos</span>
          <strong>
            {tickets.filter(ticket => ticket.status === 'Concluído').length}
          </strong>
        </article>
      </section>

      
<section class="tickets-section">
  <div class="section-heading">
    <div>
      <h2>Chamados recentes</h2>
      <p>Visualize as últimas solicitações cadastradas.</p>
    </div>
  </div>

  <div class="search-box">
    <input
      type="text"
      placeholder="Pesquisar chamado pelo título..."
      bind:value={search}
    />
  </div>

  <div class="table-wrapper">
    <table>
      <thead>
        <tr>
          <th>Chamado</th>
          <th>Categoria</th>
          <th>Prioridade</th>
          <th>Status</th>
          <th>Ações</th>
        </tr>
      </thead>

      <tbody>
        {#each filteredTickets as ticket}
          <tr>
            <td>
              <strong>{ticket.title}</strong>
              <small>#{ticket.id}</small>
            </td>

            <td>{ticket.category}</td>
            <td>{ticket.priority}</td>

            <td>
              <select
                value={ticket.status}
                onchange={(event) => {
                  ticket.status = event.currentTarget.value;
                }}
              >
                <option value="Aberto">Aberto</option>
                <option value="Em andamento">Em andamento</option>
                <option value="Concluído">Concluído</option>
              </select>
            </td>

            <td>
              <button
                onclick={() => {
                  const confirmed = confirm(
                    'Deseja excluir este chamado?'
                  );

                  if (confirmed) {
                    tickets = tickets.filter(
                      item => item.id !== ticket.id
                    );
                  }
                }}
              >
                Excluir
              </button>
            </td>
          </tr>
        {/each}
      </tbody>
    </table>
  </div>
</section>
</section>



    {#if showForm}
        <div class="modal-overlay">
          <div class="modal">
            <h2>Novo chamado</h2>
            <p>Preencha as informações abaixo.</p>

            <form onsubmit={handleSubmit}>
              <label for="title">Título do chamado</label>
              <input
                id="title"
                type="text"
                bind:value={title}
                placeholder="Ex: Problema ao acessar o sistema"
                required
              />

              <label for="description">Descrição</label>
              <textarea
                id="description"
                bind:value={description}
                placeholder="Descreva o problema..."
                required
              ></textarea>

              <label for="category">Categoria</label>
              <select id="category" bind:value={category}>
                <option value="Acesso">Acesso</option>
                <option value="Hardware">Hardware</option>
                <option value="Impressão">Impressão</option>
                <option value="Software">Software</option>
              </select>

              <label for="priority">Prioridade</label>
              <select id="priority" bind:value={priority}>
                <option value="Baixa">Baixa</option>
                <option value="Média">Média</option>
                <option value="Alta">Alta</option>
              </select>

              <div class="modal-actions">
                <button
                  type="button"
                  onclick={() => showForm = false}
                >
                  Cancelar
                </button>

                <button type="submit">
                  Cadastrar chamado
                </button>
              </div>
            </form>
          </div>
        </div>
    {/if}
  </main>
</div>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f5f6fa;
    color: #202938;
  }

  .app {
    min-height: 100vh;
    display: flex;
  }

  .sidebar {
    width: 245px;
    background: #172337;
    color: white;
    padding: 28px 20px;
    display: flex;
    flex-direction: column;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 19px;
    font-weight: bold;
    margin-bottom: 55px;
  }

  .brand-icon {
    background: #3978e8;
    padding: 9px 13px;
    border-radius: 9px;
  }

  .nav-label {
    color: #91a0b5;
    font-size: 11px;
    margin-bottom: 15px;
  }

  .nav-link {
    display: block;
    padding: 13px;
    margin-bottom: 8px;
    border-radius: 7px;
    color: #c4cede;
    text-decoration: none;
    font-size: 14px;
  }

  .nav-link.active {
    background: #294b79;
    color: white;
  }

  .sidebar-footer {
    margin-top: auto;
    display: flex;
    align-items: center;
    gap: 12px;
    border-top: 1px solid #344256;
    padding-top: 20px;
  }

  .avatar {
    background: #3978e8;
    padding: 10px;
    border-radius: 50%;
  }

  .sidebar-footer strong,
  .sidebar-footer small {
    display: block;
  }

  .sidebar-footer small {
    color: #aab6c7;
    margin-top: 5px;
  }

  .main-content {
    flex: 1;
    min-width: 0;
  }

  .topbar {
    height: 75px;
    background: white;
    border-bottom: 1px solid #e8eaf0;
    padding: 0 35px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 14px;
  }

  .user-status {
    color: #219568;
    font-size: 13px;
  }

  .content {
    padding: 38px;
    max-width: 1450px;
    margin: auto;
  }

  .page-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
    margin-bottom: 30px;
  }

  .eyebrow {
    color: #3978e8;
    font-size: 11px;
    font-weight: bold;
  }

  h1 {
    margin: 8px 0;
    font-size: 28px;
  }

  .subtitle,
  .section-heading p {
    color: #778294;
    font-size: 14px;
  }

  .new-ticket {
    border: none;
    background: #3978e8;
    color: white;
    padding: 13px 18px;
    border-radius: 7px;
    cursor: pointer;
  }

  .stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 18px;
    margin-bottom: 30px;
  }

  .stat-card {
    background: white;
    border: 1px solid #e9ebf0;
    border-radius: 10px;
    padding: 23px;
  }

  .stat-card span {
    display: block;
    color: #778294;
    font-size: 13px;
  }

  .stat-card strong {
    display: block;
    font-size: 29px;
    margin-top: 14px;
  }

  .tickets-section {
    background: white;
    border: 1px solid #e9ebf0;
    border-radius: 10px;
    padding: 25px;
  }

  .section-heading h2 {
    font-size: 18px;
    margin: 0;
  }

  .table-wrapper {
    overflow-x: auto;
    margin-top: 25px;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    text-align: left;
    font-size: 13px;
  }

  th {
    color: #778294;
    font-weight: normal;
    background: #f8f9fb;
  }

  th, td {
    padding: 16px;
    border-bottom: 1px solid #edf0f4;
    white-space: nowrap;
  }

  td strong,
  td small {
    display: block;
  }

  td small {
    color: #8993a2;
    margin-top: 5px;
  }

  @media (max-width: 900px) {
    .sidebar {
      width: 190px;
    }

    .stats {
      grid-template-columns: repeat(2, 1fr);
    }

    .content {
      padding: 25px;
    }
  }

  @media (max-width: 600px) {
    .sidebar {
      display: none;
    }

    .content {
      padding: 20px 14px;
    }

    .page-heading {
      align-items: flex-start;
      flex-direction: column;
    }

    .stats {
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .stat-card {
      padding: 15px;
    }

    .stat-card strong {
      font-size: 24px;
    }

    .topbar {
      padding: 0 15px;
    }
  }


  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.65);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    z-index: 1000;
  }

  .modal {
    background: white;
    width: 100%;
    max-width: 520px;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 15px 50px rgba(0, 0, 0, 0.2);
  }

  .modal h2 {
    margin: 0 0 8px;
    font-size: 21px;
  }

  .modal p {
    color: #778294;
    font-size: 14px;
    margin-bottom: 25px;
  }

  .modal form {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .modal label {
    font-size: 13px;
    font-weight: bold;
    margin-top: 8px;
  }

  .modal input,
  .modal textarea,
  .modal select {
    width: 100%;
    padding: 12px;
    border: 1px solid #dce1e9;
    border-radius: 7px;
    font-family: Arial, sans-serif;
    font-size: 14px;
    outline: none;
  }

  .modal input:focus,
  .modal textarea:focus,
  .modal select:focus {
    border-color: #3978e8;
  }

  .modal textarea {
    min-height: 90px;
    resize: vertical;
  }

  .modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 20px;
  }

  .modal-actions button {
    padding: 11px 16px;
    border-radius: 7px;
    cursor: pointer;
    font-size: 13px;
  }

  .modal-actions button:first-child {
    background: white;
    border: 1px solid #dce1e9;
    color: #394457;
  }

  .modal-actions button:last-child {
    background: #3978e8;
    border: none;
    color: white;
  }



  .search-box {
    margin-top: 22px;
    margin-bottom: 18px;
  }

  .search-box input {
    width: 100%;
    max-width: 400px;
    padding: 12px 14px;
    border: 1px solid #dce1e9;
    border-radius: 7px;
    font-size: 13px;
    outline: none;
  }

  .search-box input:focus {
    border-color: #3978e8;
  }


</style>

