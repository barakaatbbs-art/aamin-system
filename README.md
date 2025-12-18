<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aamin System</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f4f6f8; margin:0; padding:15px; }
    h2 { text-align:center; }
    .card { background:#fff; border-radius:10px; padding:15px; margin-bottom:15px; box-shadow:0 2px 6px rgba(0,0,0,0.1); }
    input, button { width:100%; padding:10px; margin-top:8px; border-radius:6px; border:1px solid #ccc; }
    button { background:#0d6efd; color:#fff; border:none; font-size:16px; cursor:pointer; }
    button:hover { background:#0b5ed7; }
    .contact { display:flex; justify-content:space-between; align-items:center; margin-top:10px; padding:10px; border-bottom:1px solid #eee; }
    .contact div { display:flex; gap:5px; align-items:center; }
    .contact button { background:red; padding:5px 10px; font-size:14px; border-radius:5px; }
    .contact button.edit { background:orange; color:#fff; }
    .search { margin-bottom:10px; }
    #loginCard { max-width:400px; margin:auto; margin-top:100px; }
    #dashboard { display:none; }
  </style>
</head>
<body>

<h2>Aamin System</h2>

<div id="loginCard" class="card">
  <h3>Admin Login</h3>
  <input id="adminUser" type="text" placeholder="Username" />
  <input id="adminPass" type="password" placeholder="Password" />
  <button onclick="login()">Login</button>
</div>

<div id="dashboard">
  <div class="card">
    <h3>Add / Edit Contact</h3>
    <input id="name" type="text" placeholder="Name" />
    <input id="phone" type="tel" placeholder="Phone Number" />
    <button onclick="saveContact()">Save Contact</button>
  </div>

  <div class="card">
    <input class="search" id="search" type="text" placeholder="Search by name or number" onkeyup="renderContacts()" />
    <div id="contactList"></div>
  </div>

  <button onclick="logout()">Logout</button>
</div>

<script>
// --- Admin credentials ---
const ADMIN_USERNAME = "aamin";
const ADMIN_PASSWORD = "1234";

// --- Contacts initialization (contact hore ku jira) ---
let contacts = JSON.parse(localStorage.getItem('contacts')) || [
    { name: "Mohamed Aamiin Moalin", phone: "614852525" }
];
let editIndex = -1;

// --- Admin login functions ---
function login() {
    const user = document.getElementById('adminUser').value.trim();
    const pass = document.getElementById('adminPass').value.trim();

    if(user === ADMIN_USERNAME && pass === ADMIN_PASSWORD) {
        document.getElementById('loginCard').style.display = 'none';
        document.getElementById('dashboard').style.display = 'block';
        renderContacts();
    } else {
        alert("Username ama password khalad ah!");
    }
}

function logout() {
    document.getElementById('loginCard').style.display = 'block';
    document.getElementById('dashboard').style.display = 'none';
}

// --- Contacts logic ---
function saveContact() {
    const name = document.getElementById('name').value.trim();
    const phone = document.getElementById('phone').value.trim();
    if (!name || !phone) {
        alert('Fadlan magaca iyo numberka buuxi');
        return;
    }

    if (editIndex >= 0) {
        contacts[editIndex] = { name, phone };
        editIndex = -1;
    } else {
        contacts.push({ name, phone });
    }

    localStorage.setItem('contacts', JSON.stringify(contacts));
    document.getElementById('name').value = '';
    document.getElementById('phone').value = '';
    renderContacts();
}

function renderContacts() {
    const list = document.getElementById('contactList');
    const search = document.getElementById('search').value.toLowerCase();
    list.innerHTML = '';

    contacts
      .filter(c => c.name.toLowerCase().includes(search) || c.phone.includes(search))
      .forEach((c, index) => {
        const div = document.createElement('div');
        div.className = 'contact';
        div.innerHTML = `<span>${c.name}<br><small>${c.phone}</small></span>
                         <div>
                            <a href="tel:${c.phone}">📞 Call</a>
                            <button class="edit" onclick="editContact(${index})">✏️ Edit</button>
                            <button onclick="deleteContact(${index})">🗑️ Delete</button>
                         </div>`;
        list.appendChild(div);
      });
}

function editContact(index) {
    document.getElementById('name').value = contacts[index].name;
    document.getElementById('phone').value = contacts[index].phone;
    editIndex = index;
}

function deleteContact(index) {
    if(confirm("Ma hubtaa inaad tirtirto contact-kan?")) {
        contacts.splice(index, 1);
        localStorage.setItem('contacts', JSON.stringify(contacts));
        renderContacts();
    }
}
</script>

</body>
</html>

