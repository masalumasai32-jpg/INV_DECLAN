<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simple Retail Inventory</title>
<style>
  :root {
    --bg: #f4f1ea;
    --card: #fffdf8;
    --ink: #1f2a24;
    --soft: #5c6b5a;
    --green: #2f4b3c;
    --brass: #a6803d;
    --red: #b33f32;
    --teal: #3d6b5c;
    --line: #d4d0c4;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: system-ui, -apple-system, sans-serif;
    background: var(--bg);
    color: var(--ink);
    min-height: 100vh;
  }
  .login-wrap {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  .login-box {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 32px;
    width: 100%;
    max-width: 360px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.06);
  }
  .login-box h1 { font-size: 22px; margin-bottom: 6px; }
  .login-box p { color: var(--soft); font-size: 14px; margin-bottom: 24px; }
  label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 6px; }
  input, select {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid var(--line);
    border-radius: 8px;
    font-size: 15px;
    margin-bottom: 14px;
    background: #fff;
  }
  button, .btn {
    display: inline-block;
    padding: 10px 16px;
    border: none;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    background: var(--green);
    color: #fff;
  }
  .btn-brass { background: var(--brass); }
  .btn-ghost {
    background: transparent;
    color: var(--ink);
    border: 1px solid var(--line);
  }
  .btn-block { width: 100%; }
  .btn-sm { padding: 6px 10px; font-size: 12px; }
  .app { display: flex; min-height: 100vh; }
  .sidebar {
    width: 220px;
    background: var(--green);
    color: #fff;
    padding: 20px 14px;
    display: flex;
    flex-direction: column;
    flex-shrink: 0;
  }
  .logo { font-weight: 800; font-size: 18px; margin-bottom: 4px; }
  .logo small { display: block; font-weight: 400; font-size: 11px; opacity: 0.7; }
  .nav { flex: 1; margin-top: 28px; }
  .nav-item {
    display: block;
    width: 100%;
    text-align: left;
    background: transparent;
    color: rgba(255,255,255,0.85);
    border: none;
    padding: 10px 12px;
    border-radius: 8px;
    margin-bottom: 4px;
    font-size: 14px;
    cursor: pointer;
  }
  .nav-item.active, .nav-item:hover { background: rgba(255,255,255,0.15); color: #fff; }
  .sb-foot { font-size: 12px; opacity: 0.85; margin-top: 20px; }
  .sb-foot .role { text-transform: uppercase; letter-spacing: 0.5px; margin: 4px 0 12px; }
  .main { flex: 1; padding: 24px; overflow: auto; }
  .page-title { font-size: 24px; margin-bottom: 4px; }
  .page-sub { color: var(--soft); font-size: 14px; margin-bottom: 20px; }
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 12px;
    margin-bottom: 24px;
  }
  .card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 16px;
  }
  .card.teal { border-color: #a8c5b8; background: #f0f7f4; }
  .card.red { border-color: #e0b0aa; background: #fdf4f3; }
  .card.brass { border-color: #d4b87a; background: #faf6ee; }
  .card-label { font-size: 12px; color: var(--soft); margin-bottom: 6px; }
  .card-value { font-size: 22px; font-weight: 700; }
  .card-value.neg { color: var(--red); }
  .panel {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 18px;
    margin-bottom: 18px;
  }
  .panel-title { font-size: 16px; margin-bottom: 14px; }
  table { width: 100%; border-collapse: collapse; font-size: 14px; }
  th, td { padding: 10px 8px; text-align: left; border-bottom: 1px solid var(--line); }
  th { font-size: 12px; color: var(--soft); font-weight: 600; }
  .right { text-align: right; }
  .center { text-align: center; }
  .num { font-variant-numeric: tabular-nums; }
  .stamp {
    display: inline-block;
    font-size: 10px;
    font-weight: 700;
    padding: 2px 6px;
    border-radius: 4px;
    letter-spacing: 0.3px;
  }
  .stamp-ok { background: #d8ebe3; color: var(--teal); }
  .stamp-low { background: #f5d9d5; color: var(--red); }
  .stamp-admin { background: #e8d9b8; color: #6b5420; }
  .stamp-staff { background: #dce4e0; color: var(--soft); }
  .form-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 12px;
    align-items: end;
  }
  .field { margin-bottom: 4px; }
  .alert-banner {
    background: #fdf0ee;
    border: 1px solid #e8b4ae;
    border-radius: 8px;
    padding: 12px 16px;
    margin-bottom: 18px;
    font-size: 14px;
    display: flex;
    gap: 12px;
    align-items: flex-start;
  }
  .alert-stamp {
    background: var(--red);
    color: #fff;
    font-size: 10px;
    font-weight: 700;
    padding: 3px 6px;
    border-radius: 4px;
    white-space: nowrap;
  }
  .toast {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--green);
    color: #fff;
    padding: 12px 18px;
    border-radius: 8px;
    font-size: 14px;
    z-index: 100;
    box-shadow: 0 6px 20px rgba(0,0,0,0.15);
  }
  .toast.err { background: var(--red); }
  .empty { color: var(--soft); font-size: 14px; padding: 20px 0; text-align: center; }
  .icon-btn {
    background: transparent;
    border: 1px solid var(--line);
    color: var(--ink);
    padding: 4px 8px;
    border-radius: 6px;
    font-size: 12px;
    cursor: pointer;
    margin-left: 4px;
  }
  .icon-btn:hover { background: #f0ece4; }
  @media (max-width: 700px) {
    .app { flex-direction: column; }
    .sidebar { width: 100%; }
    .nav { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 12px; }
    .nav-item { width: auto; }
  }
</style>
</head>
<body>
<div id="root"></div>
<script>
(function () {
  const STORAGE_KEY = 'simple_retail_v1';

  // ---------- State ----------
  let state = {
    users: [
      { username: 'admin', password: 'admin123', role: 'admin' },
      { username: 'staff', password: 'staff123', role: 'staff' }
    ],
    currentUser: null,
    items: [],
    sales: [],
    capital: 0,               // previous / opening capital
    capitalAdditions: [],     // new capital entries
    tab: 'dashboard',
    toast: null
  };

  // ---------- Helpers ----------
  function money(n) {
    n = Number(n) || 0;
    return 'TZS ' + n.toLocaleString('en-US', { maximumFractionDigits: 0 });
  }
  function uid() {
    return Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
  }
  function escapeHtml(s) {
    return String(s)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;');
  }
  function isAdmin() {
    return state.currentUser && state.currentUser.role === 'admin';
  }
  function showToast(msg, err) {
    state.toast = { msg, err: !!err };
    render();
    setTimeout(() => { state.toast = null; render(); }, 2800);
  }
  function save() {
    const toSave = {
      users: state.users,
      items: state.items,
      sales: state.sales,
      capital: state.capital,
      capitalAdditions: state.capitalAdditions
    };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(toSave));
  }
  function load() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const d = JSON.parse(raw);
        state.users = d.users || state.users;
        state.items = d.items || [];
        state.sales = d.sales || [];
        state.capital = d.capital || 0;
        state.capitalAdditions = d.capitalAdditions || [];
      }
    } catch (e) {}
  }

  // ---------- Business logic ----------
  function totalNewCapital() {
    return (state.capitalAdditions || []).reduce((s, a) => s + Number(a.amount || 0), 0);
  }
  function totalCapitalAll() {
    return Number(state.capital) + totalNewCapital();
  }
  function stockValue() {
    return state.items.reduce((s, i) => s + (Number(i.cost) * Number(i.stock)), 0);
  }
  function totalRevenue() {
    return state.sales.reduce((s, x) => s + Number(x.revenue || 0), 0);
  }
  function profitBySource() {
    let original = 0, restock = 0;
    state.sales.forEach(s => {
      if (s.source === 'restock') restock += Number(s.profit || 0);
      else original += Number(s.profit || 0);
    });
    return { originalProfit: original, restockProfit: restock, total: original + restock };
  }
  function lowStockItems() {
    return state.items.filter(i => Number(i.stock) < 5);
  }

  function doLogin(user, pass) {
    const u = state.users.find(x => x.username === user && x.password === pass);
    if (!u) {
      showToast('Wrong username or passcode', true);
      return;
    }
    state.currentUser = { username: u.username, role: u.role };
    state.tab = 'dashboard';
    render();
  }
  function doLogout() {
    state.currentUser = null;
    render();
  }

  function addItem(data) {
    if (!isAdmin()) return;
    const name = (data.name || '').trim();
    if (!name) { showToast('Item name required', true); return; }
    const cost = Number(data.cost) || 0;
    const price = Number(data.price) || 0;
    const stock = Number(data.stock) || 0;
    state.items.push({
      id: uid(),
      name,
      category: (data.category || 'General').trim(),
      cost,
      price,
      stock,
      restockCost: cost   // default; updated on restock
    });
    save();
    showToast('Item added');
    render();
  }
  function removeItem(id) {
    if (!isAdmin()) return;
    if (!confirm('Remove this item permanently?')) return;
    state.items = state.items.filter(i => i.id !== id);
    save();
    showToast('Item removed');
    render();
  }
  function restockItem(id, qty, newCap, rcost) {
    if (!isAdmin()) return;
    const item = state.items.find(i => i.id === id);
    if (!item) return;
    qty = Number(qty);
    rcost = Number(rcost);
    newCap = Number(newCap) || 0;
    if (!qty || qty <= 0) { showToast('Invalid quantity', true); return; }
    item.stock = Number(item.stock) + qty;
    item.restockCost = rcost;           // cost used for future sales from this restock
    if (newCap > 0) {
      state.capitalAdditions.push({
        id: uid(),
        amount: newCap,
        description: 'Restock: ' + item.name,
        date: new Date().toISOString()
      });
    }
    save();
    showToast('Restocked ' + qty + ' units');
    render();
  }
  function editItemPrice(id) {
    if (!isAdmin()) return;
    const item = state.items.find(i => i.id === id);
    if (!item) return;
    const code = prompt('Admin passcode required to change price:');
    if (code === null) return;
    const me = state.users.find(u => u.username === state.currentUser.username);
    if (!me || me.password !== code) {
      showToast('Wrong passcode', true);
      return;
    }
    const p = prompt('New selling price (TZS):', String(item.price));
    if (p === null) return;
    const price = Number(p);
    if (isNaN(price) || price < 0) { showToast('Invalid price', true); return; }
    item.price = price;
    save();
    showToast('Price updated');
    render();
  }
  function recordSale(itemId, qty) {
    qty = Number(qty);
    const item = state.items.find(i => i.id === itemId);
    if (!item) { showToast('Item not found', true); return; }
    if (!qty || qty <= 0) { showToast('Invalid quantity', true); return; }
    if (qty > Number(item.stock)) {
      showToast('Not enough stock (only ' + item.stock + ' left)', true);
      return;
    }
    // Prefer restock cost if available, else opening cost
    const unitCost = (item.restockCost != null) ? Number(item.restockCost) : Number(item.cost);
    const revenue = qty * Number(item.price);
    const profit = revenue - (qty * unitCost);
    const source = (item.restockCost != null && item.restockCost !== item.cost) ? 'restock' : 'opening';

    item.stock = Number(item.stock) - qty;
    state.sales.unshift({
      id: uid(),
      itemId: item.id,
      itemName: item.name,
      qty,
      revenue,
      profit,
      source,
      soldBy: state.currentUser.username,
      date: new Date().toISOString()
    });
    save();
    showToast('Sale recorded');
    render();
  }
  function setCapital(val) {
    if (!isAdmin()) return;
    const code = prompt('Admin passcode required:');
    if (code === null) return;
    const me = state.users.find(u => u.username === state.currentUser.username);
    if (!me || me.password !== code) {
      showToast('Wrong passcode', true);
      return;
    }
    state.capital = Number(val) || 0;
    save();
    showToast('Previous capital saved');
    render();
  }
  function addNewCapital(amt, desc) {
    if (!isAdmin()) return;
    amt = Number(amt);
    if (!amt || amt <= 0) { showToast('Enter a valid amount', true); return; }
    state.capitalAdditions.push({
      id: uid(),
      amount: amt,
      description: (desc || 'Additional investment').trim(),
      date: new Date().toISOString()
    });
    save();
    showToast('New capital added');
    render();
  }
  function addMember(data) {
    if (!isAdmin()) return;
    const username = (data.username || '').trim();
    const password = data.password || '';
    if (!username || !password) { showToast('Username and passcode required', true); return; }
    if (state.users.some(u => u.username === username)) {
      showToast('Username already exists', true);
      return;
    }
    state.users.push({
      username,
      password,
      role: data.role === 'admin' ? 'admin' : 'staff'
    });
    save();
    showToast('Member added');
    render();
  }
  function removeMember(username) {
    if (!isAdmin()) return;
    if (username === state.currentUser.username) return;
    if (!confirm('Remove member "' + username + '"?')) return;
    state.users = state.users.filter(u => u.username !== username);
    save();
    showToast('Member removed');
    render();
  }
  function changeOwnPasscode() {
    const me = state.users.find(u => u.username === state.currentUser.username);
    if (!me) return;
    const old = prompt('Current passcode:');
    if (old === null) return;
    if (old !== me.password) { showToast('Wrong current passcode', true); return; }
    const neu = prompt('New passcode:');
    if (neu === null || !neu) return;
    me.password = neu;
    save();
    showToast('Passcode changed');
  }

  // ---------- Render ----------
  function render() {
    const root = document.getElementById('root');
    if (!state.currentUser) {
      root.innerHTML = renderLogin();
      wireLogin();
      return;
    }
    root.innerHTML = renderApp();
    wireApp();
  }

  function renderLogin() {
    return `
      <div class="login-wrap">
        <div class="login-box">
          <h1>Retail Inventory</h1>
          <p>Track stock, sales, capital & profit</p>
          <form id="loginForm">
            <label>Username</label>
            <input type="text" id="loginUser" required autocomplete="username">
            <label>Passcode</label>
            <input type="password" id="loginPass" required autocomplete="current-password">
            <button type="submit" class="btn btn-block">Log in</button>
          </form>
          <p style="margin-top:18px;font-size:12px;color:var(--soft)">
            Default: admin / admin123 &nbsp;·&nbsp; staff / staff123
          </p>
        </div>
      </div>`;
  }

  function renderApp() {
    const admin = isAdmin();
    const low = lowStockItems();
    const nav = [
      ['dashboard', 'Dashboard'],
      ['inventory', 'Inventory'],
      ['sell', 'Record Sale'],
      ['sales', 'Sales Log']
    ];
    if (admin) {
      nav.push(['capital', 'Capital']);
      nav.push(['members', 'Members']);
    }
    const navHtml = nav.map(([id, label]) =>
      `<button class="nav-item${state.tab === id ? ' active' : ''}" data-tab="${id}">${label}</button>`
    ).join('');

    let page = '';
    if (state.tab === 'dashboard') page = renderDashboard(admin, low);
    else if (state.tab === 'inventory') page = renderInventory(admin);
    else if (state.tab === 'sell') page = renderSell();
    else if (state.tab === 'sales') page = renderSalesLog(admin);
    else if (state.tab === 'members' && admin) page = renderMembers();
    else if (state.tab === 'capital' && admin) page = renderCapital();
    else page = renderDashboard(admin, low);

    const toast = state.toast
      ? `<div class="toast${state.toast.err ? ' err' : ''}">${escapeHtml(state.toast.msg)}</div>`
      : '';

    return `
      <div class="app">
        <div class="sidebar">
          <div class="logo">RETAIL INV<small>INVENTORY SYSTEM</small></div>
          <div class="nav">${navHtml}</div>
          <div class="sb-foot">
            <div>${escapeHtml(state.currentUser.username)}</div>
            <div class="role">${state.currentUser.role}</div>
            <button class="btn btn-ghost btn-block" id="logoutBtn" style="color:#fff;border-color:rgba(255,255,255,0.3)">Log out</button>
          </div>
        </div>
        <div class="main">${page}</div>
      </div>${toast}`;
  }

  function renderDashboard(admin, low) {
    let html = `<div class="page-title">Dashboard</div>
      <p class="page-sub">${admin ? 'Capital, sales money & profit overview' : 'Stock and sales only'}</p>`;

    if (low.length) {
      html += `<div class="alert-banner">
        <div class="alert-stamp">LOW STOCK</div>
        <div>${low.length} item${low.length > 1 ? 's are' : ' is'} below 5 units:
          ${low.map(i => escapeHtml(i.name) + ' (' + i.stock + ')').join(', ')}. Restock soon.</div>
      </div>`;
    }

    html += '<div class="cards">';
    if (admin) {
      const pb = profitBySource();
      html += `
        <div class="card brass"><div class="card-label">Previous capital</div><div class="card-value">${money(state.capital)}</div></div>
        <div class="card brass"><div class="card-label">New capital</div><div class="card-value">${money(totalNewCapital())}</div>
          <div style="margin-top:10px"><button type="button" class="btn btn-brass btn-block btn-sm" id="dashAddCapital">+ Add new capital</button></div></div>
        <div class="card"><div class="card-label">Total capital</div><div class="card-value">${money(totalCapitalAll())}</div></div>
        <div class="card"><div class="card-label">Stock value (at cost)</div><div class="card-value">${money(stockValue())}</div></div>
        <div class="card teal"><div class="card-label">Sales revenue</div><div class="card-value">${money(totalRevenue())}</div></div>
        <div class="card ${pb.originalProfit < 0 ? 'red' : 'teal'}"><div class="card-label">Profit — opening stock</div><div class="card-value${pb.originalProfit < 0 ? ' neg' : ''}">${money(pb.originalProfit)}</div></div>
        <div class="card ${pb.restockProfit < 0 ? 'red' : 'teal'}"><div class="card-label">Profit — restocked</div><div class="card-value${pb.restockProfit < 0 ? ' neg' : ''}">${money(pb.restockProfit)}</div></div>
        <div class="card ${pb.total < 0 ? 'red' : 'teal'}"><div class="card-label">Total profit</div><div class="card-value${pb.total < 0 ? ' neg' : ''}">${money(pb.total)}</div></div>`;
    }
    html += `
      <div class="card red"><div class="card-label">Low stock items</div><div class="card-value${low.length ? ' neg' : ''}">${low.length}</div></div>
      <div class="card"><div class="card-label">Items tracked</div><div class="card-value">${state.items.length}</div></div>`;
    if (!admin) {
      const today = state.sales.filter(s => new Date(s.date).toDateString() === new Date().toDateString()).length;
      html += `<div class="card teal"><div class="card-label">Sales today (count)</div><div class="card-value">${today}</div></div>`;
    }
    html += '</div>';

    html += `<div class="panel"><div class="panel-title">Recent Sales</div>${salesTable(state.sales.slice(0, 6), admin)}</div>`;
    return html;
  }

  function stockStamp(stock) {
    return Number(stock) < 5
      ? '<span class="stamp stamp-low">REORDER</span>'
      : '<span class="stamp stamp-ok">IN STOCK</span>';
  }

  function renderInventory(admin) {
    const head = `<th>Item</th><th>Category</th>
      ${admin ? '<th class="right">Cost</th>' : ''}
      <th class="right">Price</th><th class="right">Stock</th><th class="center">Status</th>
      ${admin ? '<th class="right">Actions</th>' : ''}`;

    const rows = state.items.map(i => `
      <tr>
        <td>${escapeHtml(i.name)}</td>
        <td>${escapeHtml(i.category)}</td>
        ${admin ? `<td class="num right">${money(i.cost)}</td>` : ''}
        <td class="num right">${money(i.price)}</td>
        <td class="num right">${i.stock}</td>
        <td class="center">${stockStamp(i.stock)}</td>
        ${admin ? `<td class="right">
          <button class="icon-btn" data-restock="${i.id}">+ Restock</button>
          <button class="icon-btn" data-editprice="${i.id}">Price</button>
          <button class="icon-btn" data-remove="${i.id}">Remove</button>
        </td>` : ''}
      </tr>`).join('');

    const table = state.items.length
      ? `<table><thead><tr>${head}</tr></thead><tbody>${rows}</tbody></table>`
      : `<div class="empty">No items yet. ${admin ? 'Add your first item below.' : 'Ask admin to add stock.'}</div>`;

    const addForm = admin ? `
      <div class="panel">
        <div class="panel-title">Add New Item</div>
        <form id="addItemForm">
          <div class="form-row">
            <div class="field"><label>Item Name</label><input type="text" id="newName" required></div>
            <div class="field"><label>Category</label><input type="text" id="newCategory" placeholder="General"></div>
            <div class="field"><label>Cost Price</label><input type="number" id="newCost" step="0.01" min="0" required></div>
            <div class="field"><label>Sale Price</label><input type="number" id="newPrice" step="0.01" min="0" required></div>
            <div class="field"><label>Opening Stock</label><input type="number" id="newStock" min="0" required></div>
            <div class="field"><button type="submit" class="btn btn-block">Add Item</button></div>
          </div>
        </form>
      </div>` : '';

    return `<div class="page-title">Inventory</div>
      <p class="page-sub">Admin can restock and change selling price (passcode required for price).</p>
      <div class="panel">${table}</div>${addForm}`;
  }

  function renderSell() {
    const options = state.items.map(i =>
      `<option value="${i.id}">${escapeHtml(i.name)} — ${i.stock} left — ${money(i.price)}</option>`
    ).join('');
    const body = state.items.length ? `
      <form id="sellForm">
        <div class="form-row">
          <div class="field"><label>Item</label><select id="sellItem" required>${options}</select></div>
          <div class="field"><label>Quantity</label><input type="number" id="sellQty" min="1" value="1" required></div>
          <div class="field"><button type="submit" class="btn btn-brass btn-block">Record Sale</button></div>
        </div>
      </form>` : '<div class="empty">No items in inventory yet.</div>';

    return `<div class="page-title">Record Sale</div>
      <p class="page-sub">Stock is updated automatically</p>
      <div class="panel">${body}</div>
      <div class="panel"><div class="panel-title">Recent Sales</div>${salesTable(state.sales.slice(0, 8), isAdmin())}</div>`;
  }

  function salesTable(list, showMoney) {
    if (!list.length) return '<div class="empty">No sales recorded yet.</div>';
    const head = `<th>Item</th><th class="right">Qty</th>
      ${showMoney ? '<th class="right">Revenue</th><th class="right">Profit</th><th>Source</th>' : ''}
      <th>Sold By</th><th>When</th>`;
    const rows = list.map(s => {
      const d = new Date(s.date);
      return `<tr>
        <td>${escapeHtml(s.itemName)}</td>
        <td class="num right">${s.qty}</td>
        ${showMoney ? `
          <td class="num right">${money(s.revenue)}</td>
          <td class="num right" style="color:${s.profit < 0 ? 'var(--red)' : 'var(--teal)'}">${money(s.profit)}</td>
          <td>${s.source === 'restock' ? '<span class="stamp stamp-admin">RESTOCK</span>' : '<span class="stamp stamp-ok">OPENING</span>'}</td>` : ''}
        <td>${escapeHtml(s.soldBy)}</td>
        <td style="font-size:12px;color:var(--soft)">${d.toLocaleDateString()} ${d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}</td>
      </tr>`;
    }).join('');
    return `<table><thead><tr>${head}</tr></thead><tbody>${rows}</tbody></table>`;
  }

  function renderSalesLog(admin) {
    return `<div class="page-title">Sales Log</div>
      <p class="page-sub">${admin ? 'Full history with revenue & profit' : 'Quantities only'}</p>
      <div class="panel">${salesTable(state.sales, admin)}</div>`;
  }

  function renderMembers() {
    const rows = state.users.map(u => {
      const badge = u.role === 'admin'
        ? '<span class="stamp stamp-admin">ADMIN</span>'
        : '<span class="stamp stamp-staff">STAFF</span>';
      const canRemove = u.username !== state.currentUser.username;
      return `<tr>
        <td>${escapeHtml(u.username)}</td>
        <td>${badge}</td>
        <td class="right">${canRemove
          ? `<button class="icon-btn" data-removeuser="${escapeHtml(u.username)}">Remove</button>`
          : '<span style="color:var(--soft);font-size:12px">You</span>'}</td>
      </tr>`;
    }).join('');

    return `<div class="page-title">Members</div>
      <p class="page-sub">Who can access the system</p>
      <div class="panel">
        <table><thead><tr><th>Username</th><th>Role</th><th class="right">Actions</th></tr></thead>
        <tbody>${rows}</tbody></table>
      </div>
      <div class="panel">
        <div class="panel-title">Change your passcode</div>
        <button type="button" class="btn" id="btnChangePass">Change passcode</button>
      </div>
      <div class="panel">
        <div class="panel-title">Add Member</div>
        <form id="addMemberForm">
          <div class="form-row">
            <div class="field"><label>Username</label><input type="text" id="memUser" required></div>
            <div class="field"><label>Passcode</label><input type="password" id="memPass" required></div>
            <div class="field"><label>Role</label>
              <select id="memRole"><option value="staff">Staff</option><option value="admin">Admin</option></select>
            </div>
            <div class="field"><button type="submit" class="btn btn-block">Add Member</button></div>
          </div>
        </form>
      </div>`;
  }

  function renderCapital() {
    const rows = (state.capitalAdditions || []).slice().reverse().map(a => `
      <tr>
        <td>${new Date(a.date).toLocaleString()}</td>
        <td>${escapeHtml(a.description || '')}</td>
        <td class="num right">${money(a.amount)}</td>
      </tr>`).join('') || '<tr><td colspan="3" class="empty">No new capital entries yet</td></tr>';

    return `<div class="page-title">Capital</div>
      <p class="page-sub">Previous capital is kept separate from new additions</p>
      <div class="cards">
        <div class="card brass"><div class="card-label">Previous Capital</div><div class="card-value">${money(state.capital)}</div></div>
        <div class="card brass"><div class="card-label">New Capital</div><div class="card-value">${money(totalNewCapital())}</div></div>
        <div class="card"><div class="card-label">Combined Total</div><div class="card-value">${money(totalCapitalAll())}</div></div>
      </div>
      <div class="panel">
        <div class="panel-title">Update Previous Capital</div>
        <form id="capitalForm">
          <div class="form-row">
            <div class="field"><label>Previous / Opening Capital (TZS)</label>
              <input type="number" id="capitalInput" step="1" min="0" value="${state.capital}" required>
            </div>
            <div class="field"><button type="submit" class="btn btn-block">Save Previous Capital</button></div>
          </div>
        </form>
        <p style="font-size:12px;color:var(--soft);margin-top:10px">Requires admin passcode. Does not change New Capital list.</p>
      </div>
      <div class="panel">
        <div class="panel-title">Add New Capital</div>
        <form id="newCapitalForm">
          <div class="form-row">
            <div class="field"><label>Amount (TZS)</label><input type="number" id="newCapAmt" min="1" required></div>
            <div class="field"><label>Description</label><input type="text" id="newCapDesc" placeholder="e.g. Extra investment"></div>
            <div class="field"><button type="submit" class="btn btn-block">Add New Capital</button></div>
          </div>
        </form>
      </div>
      <div class="panel">
        <div class="panel-title">New Capital History</div>
        <table><thead><tr><th>When</th><th>Description</th><th class="right">Amount</th></tr></thead>
        <tbody>${rows}</tbody></table>
      </div>`;
  }

  // ---------- Wiring ----------
  function wireLogin() {
    const form = document.getElementById('loginForm');
    if (form) form.addEventListener('submit', e => {
      e.preventDefault();
      doLogin(
        document.getElementById('loginUser').value.trim(),
        document.getElementById('loginPass').value
      );
    });
  }

  function wireApp() {
    const logout = document.getElementById('logoutBtn');
    if (logout) logout.addEventListener('click', doLogout);

    document.querySelectorAll('.nav-item').forEach(el => {
      el.addEventListener('click', () => {
        state.tab = el.getAttribute('data-tab');
        render();
      });
    });

    const addItemForm = document.getElementById('addItemForm');
    if (addItemForm) addItemForm.addEventListener('submit', e => {
      e.preventDefault();
      addItem({
        name: document.getElementById('newName').value,
        category: document.getElementById('newCategory').value,
        cost: document.getElementById('newCost').value,
        price: document.getElementById('newPrice').value,
        stock: document.getElementById('newStock').value
      });
    });

    document.querySelectorAll('[data-remove]').forEach(btn => {
      btn.addEventListener('click', () => removeItem(btn.getAttribute('data-remove')));
    });
    document.querySelectorAll('[data-restock]').forEach(btn => {
      btn.addEventListener('click', () => {
        const id = btn.getAttribute('data-restock');
        const item = state.items.find(i => i.id === id);
        const qty = prompt('Restock quantity for "' + (item ? item.name : 'item') + '":', '10');
        if (qty === null) return;
        const rcost = prompt('Cost per unit for THIS restock (TZS)\n(Used for restock profit calculation)', item ? String(item.cost) : '0');
        if (rcost === null) return;
        const cap = prompt('New capital for this restock (TZS)?\nLeave 0 if using existing funds.', '0');
        if (cap === null) return;
        restockItem(id, qty, cap, rcost);
      });
    });
    document.querySelectorAll('[data-editprice]').forEach(btn => {
      btn.addEventListener('click', () => editItemPrice(btn.getAttribute('data-editprice')));
    });

    const sellForm = document.getElementById('sellForm');
    if (sellForm) sellForm.addEventListener('submit', e => {
      e.preventDefault();
      recordSale(
        document.getElementById('sellItem').value,
        document.getElementById('sellQty').value
      );
    });

    const capitalForm = document.getElementById('capitalForm');
    if (capitalForm) capitalForm.addEventListener('submit', e => {
      e.preventDefault();
      setCapital(document.getElementById('capitalInput').value);
    });

    const newCapForm = document.getElementById('newCapitalForm');
    if (newCapForm) newCapForm.addEventListener('submit', e => {
      e.preventDefault();
      addNewCapital(
        document.getElementById('newCapAmt').value,
        document.getElementById('newCapDesc').value
      );
    });

    const dashCap = document.getElementById('dashAddCapital');
    if (dashCap) dashCap.addEventListener('click', () => {
      const amt = prompt('New capital amount (TZS):');
      if (amt === null) return;
      const desc = prompt('Description (optional):', 'Additional investment');
      if (desc === null) return;
      addNewCapital(amt, desc || 'Additional investment');
    });

    const addMemberForm = document.getElementById('addMemberForm');
    if (addMemberForm) addMemberForm.addEventListener('submit', e => {
      e.preventDefault();
      addMember({
        username: document.getElementById('memUser').value,
        password: document.getElementById('memPass').value,
        role: document.getElementById('memRole').value
      });
    });

    document.querySelectorAll('[data-removeuser]').forEach(btn => {
      btn.addEventListener('click', () => removeMember(btn.getAttribute('data-removeuser')));
    });

    const btnPass = document.getElementById('btnChangePass');
    if (btnPass) btnPass.addEventListener('click', changeOwnPasscode);
  }

  // Start
  load();
  render();
})();
</script>
</body>
</html>
