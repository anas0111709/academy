<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Academy Subscription Tracker</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; background: #1e1e2f; padding: 20px; }
        .container { max-width: 1000px; margin: 0 auto; }
        .card { background: #2d2d44; padding: 20px; margin-bottom: 20px; border-radius: 10px; color: white; }
        .card h2 { margin-bottom: 15px; }
        input, button { padding: 10px; margin: 5px; border-radius: 5px; border: none; }
        input { width: 200px; }
        button { background: #4CAF50; color: white; cursor: pointer; }
        button:hover { background: #45a049; }
        .delete-btn { background: #f44336; }
        .delete-btn:hover { background: #da190b; }
        table { width: 100%; background: white; color: black; border-collapse: collapse; border-radius: 10px; overflow: hidden; }
        th, td { padding: 12px; text-align: left; border-bottom: 1px solid #ddd; }
        th { background: #4CAF50; color: white; }
        .status-paid { color: green; font-weight: bold; }
        .status-unpaid { color: red; font-weight: bold; }
    </style>
</head>
<body>
<div class="container">
    <h1 style="color:white;">🏆 Academy Subscription Tracker</h1>
    
    <div class="card">
        <h2>➕ Add Player</h2>
        <input type="text" id="playerName" placeholder="Full Name">
        <input type="text" id="playerId" placeholder="ID Code (optional)">
        <button id="addBtn">Add Player</button>
    </div>
    
    <div class="card">
        <h2>💰 Mark Payment</h2>
        <input type="text" id="payId" placeholder="Enter ID Code">
        <button id="payBtn">Mark as Paid</button>
    </div>
    
    <div class="card">
        <h2>🔍 Search</h2>
        <input type="text" id="searchInput" placeholder="Search by name or ID">
    </div>
    
    <div class="card">
        <h2>📋 Player List</h2>
        <div style="overflow-x: auto;">
            <table>
                <thead><tr><th>ID</th><th>Name</th><th>Status</th><th>Payment Date</th><th>Action</th></tr></thead>
                <tbody id="playerList"></tbody>
            </table>
        </div>
    </div>
</div>

<script>
    let players = JSON.parse(localStorage.getItem('academy_players')) || [];

    function save() {
        localStorage.setItem('academy_players', JSON.stringify(players));
        render();
    }

    function generateId() {
        let max = 0;
        players.forEach(p => {
            let num = parseInt(p.id.replace('ACAD-', ''));
            if (!isNaN(num) && num > max) max = num;
        });
        return 'ACAD-' + String(max + 1).padStart(3, '0');
    }

    function render() {
        let search = document.getElementById('searchInput')?.value.toLowerCase() || '';
        let filtered = players.filter(p => 
            p.name.toLowerCase().includes(search) || 
            p.id.toLowerCase().includes(search)
        );
        
        let tbody = document.getElementById('playerList');
        if (filtered.length === 0) {
            tbody.innerHTML = '<tr><td colspan="5">No players found</td></tr>';
            return;
        }
        
        tbody.innerHTML = filtered.map(p => `
            <tr>
                <td><strong>${escapeHtml(p.id)}</strong></td>
                <td>${escapeHtml(p.name)}</td>
                <td class="${p.status === 'paid' ? 'status-paid' : 'status-unpaid'}">
                    ${p.status === 'paid' ? '✅ PAID' : '❌ UNPAID'}
                </td>
                <td>${p.paymentDate || '-'}</td>
                <td>
                    ${p.status !== 'paid' ? `<button class="pay" data-id="${p.id}">💰 Pay</button>` : ''}
                    <button class="delete" data-id="${p.id}">🗑️ Delete</button>
                </td>
            </tr>
        `).join('');
        
        document.querySelectorAll('.pay').forEach(btn => {
            btn.onclick = () => markPaid(btn.dataset.id);
        });
        document.querySelectorAll('.delete').forEach(btn => {
            btn.onclick = () => deletePlayer(btn.dataset.id);
        });
    }

    function escapeHtml(str) {
        if (!str) return '';
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        });
    }

    function addPlayer() {
        let name = document.getElementById('playerName').value.trim();
        let customId = document.getElementById('playerId').value.trim().toUpperCase();
        
        if (!name) {
            alert('Please enter a name');
            return;
        }
        
        let id = customId;
        if (!id) {
            id = generateId();
        } else {
            if (players.some(p => p.id === id)) {
                alert('ID Code already exists');
                return;
            }
        }
        
        players.push({
            id: id,
            name: name,
            status: 'unpaid',
            paymentDate: null
        });
        
        save();
        document.getElementById('playerName').value = '';
        document.getElementById('playerId').value = '';
        alert(`Player added with ID: ${id}`);
    }

    function markPaid(id) {
        let player = players.find(p => p.id === id);
        if (player && player.status !== 'paid') {
            player.status = 'paid';
            player.paymentDate = new Date().toLocaleDateString();
            save();
            alert(`Payment recorded for ${player.name}`);
        } else if (player && player.status === 'paid') {
            alert('Player already paid');
        } else {
            alert('Player not found');
        }
    }

    function deletePlayer(id) {
        if (confirm(`Delete player with ID ${id}? This cannot be undone.`)) {
            players = players.filter(p => p.id !== id);
            save();
            alert('Player deleted');
        }
    }

    document.getElementById('addBtn').onclick = addPlayer;
    document.getElementById('payBtn').onclick = () => {
        let id = document.getElementById('payId').value.trim().toUpperCase();
        if (!id) { alert('Enter ID Code'); return; }
        markPaid(id);
        document.getElementById('payId').value = '';
    };
    document.getElementById('searchInput').oninput = () => render();
    
    render();
</script>
</body>
</html>
