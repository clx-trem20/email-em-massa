<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bulk Email Sender - Mensagens Personalizadas</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }

        .custom-shadow {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }

        .scroll-custom::-webkit-scrollbar {
            width: 6px;
        }
        .scroll-custom::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        .scroll-custom::-webkit-scrollbar-thumb {
            background: #888;
            border-radius: 10px;
        }
        .scroll-custom::-webkit-scrollbar-thumb:hover {
            background: #555;
        }
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-6xl mx-auto">
        <header class="mb-8 text-center">
            <h1 class="text-3xl font-bold text-gray-800">Gerenciador de E-mail Pro</h1>
            <p class="text-gray-600">Suporte para nome, e-mail e mensagem personalizada.</p>
        </header>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            
            <!-- Coluna de Configurações e Adição -->
            <div class="lg:col-span-1 space-y-6">
                
                <!-- Adicionar Único -->
                <div class="bg-white p-6 rounded-xl custom-shadow">
                    <h2 class="text-lg font-semibold mb-4 flex items-center gap-2 text-blue-600">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
                        </svg>
                        Novo Contato
                    </h2>
                    <div class="space-y-3">
                        <input type="text" id="inputName" placeholder="Nome" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                        <input type="email" id="inputEmail" placeholder="E-mail" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none">
                        <textarea id="inputMsg" placeholder="Mensagem específica para esta pessoa" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 outline-none text-sm" rows="2"></textarea>
                        <button onclick="addSingleContact()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-2 rounded-lg transition">
                            Adicionar à Lista
                        </button>
                    </div>
                </div>

                <!-- Adicionar em Massa -->
                <div class="bg-white p-6 rounded-xl custom-shadow">
                    <h2 class="text-lg font-semibold mb-4 flex items-center gap-2 text-purple-600">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
                        </svg>
                        Importação em Massa
                    </h2>
                    <p class="text-xs text-gray-500 mb-2 font-medium">Formato: Nome, E-mail, Mensagem</p>
                    <textarea id="bulkInput" rows="8" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-500 outline-none text-sm font-mono" placeholder="Carlos, carlos@gmail.com, Olá Carlos!&#10;Ana, ana@site.com, Oi Ana, tudo bem?"></textarea>
                    <button onclick="addBulkContacts()" class="w-full mt-2 bg-purple-600 hover:bg-purple-700 text-white font-medium py-2 rounded-lg transition">
                        Processar Lista Completa
                    </button>
                </div>
            </div>

            <!-- Coluna da Lista e Disparo -->
            <div class="lg:col-span-2 space-y-6">
                
                <!-- Assunto Global -->
                <div class="bg-white p-6 rounded-xl custom-shadow">
                    <div class="flex items-center gap-2 mb-4">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                        </svg>
                        <h2 class="text-lg font-semibold">Assunto do E-mail</h2>
                    </div>
                    <input type="text" id="emailSubject" placeholder="Digite o assunto que aparecerá para todos..." class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-green-500 outline-none font-semibold">
                </div>

                <!-- Lista de Contatos -->
                <div class="bg-white rounded-xl custom-shadow overflow-hidden">
                    <div class="p-4 border-b border-gray-100 flex justify-between items-center bg-gray-50">
                        <h2 class="font-semibold text-gray-800 italic">Destinatários na Fila: <span id="contactCount" class="text-blue-600">0</span></h2>
                        <button onclick="clearList()" class="text-red-500 hover:text-red-700 text-xs font-bold uppercase tracking-tighter">Zerar Lista</button>
                    </div>
                    
                    <div id="contactList" class="max-h-[500px] overflow-y-auto scroll-custom">
                        <div id="emptyState" class="p-12 text-center text-gray-400">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto mb-2 opacity-20" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                            </svg>
                            Sua lista está vazia.
                        </div>
                    </div>

                    <div class="p-6 bg-gray-50 border-t border-gray-100">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <button onclick="sendEmails(true)" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-4 rounded-xl shadow transition-all flex items-center justify-center gap-2 text-sm">
                                ENVIAR EM MASSA (CÓPIA OCULTA)
                            </button>
                            <p class="text-[10px] text-gray-500 flex items-center px-2">
                                * O envio em massa utiliza o Assunto acima e coloca todos os e-mails em BCC.
                            </p>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- Toast -->
    <div id="toast" class="fixed bottom-5 right-5 bg-gray-900 text-white px-6 py-3 rounded-lg shadow-2xl opacity-0 transition-opacity pointer-events-none z-50">
        Mensagem
    </div>

    <script>
        let contacts = [];

        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.innerText = msg;
            toast.classList.remove('opacity-0');
            setTimeout(() => toast.classList.add('opacity-0'), 3000);
        }

        function updateUI() {
            const listContainer = document.getElementById('contactList');
            const countDisplay = document.getElementById('contactCount');
            const emptyState = document.getElementById('emptyState');
            
            listContainer.innerHTML = '';
            countDisplay.innerText = contacts.length;

            if (contacts.length === 0) {
                listContainer.appendChild(emptyState);
                return;
            }

            contacts.forEach((contact, index) => {
                const div = document.createElement('div');
                div.className = "p-4 border-b border-gray-100 hover:bg-gray-50 transition group flex flex-col md:flex-row md:items-center gap-4";
                div.innerHTML = `
                    <div class="flex-grow">
                        <div class="flex items-center gap-2">
                            <span class="font-bold text-gray-800">${contact.name}</span>
                            <span class="text-xs text-blue-500 font-mono bg-blue-50 px-2 py-0.5 rounded">${contact.email}</span>
                        </div>
                        <p class="text-sm text-gray-600 mt-1 italic line-clamp-1">"${contact.message}"</p>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <button onclick="sendIndividual(${index})" title="Enviar apenas para este" class="bg-green-100 text-green-700 hover:bg-green-600 hover:text-white p-2 rounded-lg transition-colors">
                             <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                            </svg>
                        </button>
                        <button onclick="removeContact(${index})" title="Remover" class="text-gray-300 hover:text-red-500 p-2 transition-colors">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                            </svg>
                        </button>
                    </div>
                `;
                listContainer.appendChild(div);
            });
        }

        function addSingleContact() {
            const name = document.getElementById('inputName').value.trim();
            const email = document.getElementById('inputEmail').value.trim();
            const message = document.getElementById('inputMsg').value.trim();

            if (!name || !email) {
                showToast("Nome e E-mail são obrigatórios!");
                return;
            }

            contacts.push({ name, email, message: message || "(Sem mensagem personalizada)" });
            
            document.getElementById('inputName').value = '';
            document.getElementById('inputEmail').value = '';
            document.getElementById('inputMsg').value = '';
            
            updateUI();
            showToast("Adicionado!");
        }

        function addBulkContacts() {
            const text = document.getElementById('bulkInput').value;
            const lines = text.split('\n');
            let added = 0;

            lines.forEach(line => {
                if (line.trim() === '') return;
                
                // Divide por vírgula e limpa espaços
                const parts = line.split(',').map(s => s.trim());
                
                if (parts.length >= 2) {
                    const name = parts[0];
                    const email = parts[1];
                    // Pega tudo o que sobrar depois da segunda vírgula como a mensagem
                    const message = parts.slice(2).join(', ').trim();
                    
                    if (email.includes('@')) {
                        contacts.push({ 
                            name, 
                            email, 
                            message: message || "(Sem mensagem personalizada)" 
                        });
                        added++;
                    }
                }
            });

            if (added > 0) {
                document.getElementById('bulkInput').value = '';
                updateUI();
                showToast(`${added} contatos importados!`);
            } else {
                showToast("Formato inválido. Use: Nome, Email, Mensagem");
            }
        }

        function sendIndividual(index) {
            const contact = contacts[index];
            const subject = document.getElementById('emailSubject').value.trim() || "Olá " + contact.name;
            const mailto = `mailto:${contact.email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(contact.message)}`;
            window.location.href = mailto;
        }

        function removeContact(index) {
            contacts.splice(index, 1);
            updateUI();
        }

        function clearList() {
            if (confirm("Deseja limpar toda a lista?")) {
                contacts = [];
                updateUI();
            }
        }

        function sendEmails() {
            if (contacts.length === 0) {
                showToast("Lista vazia!");
                return;
            }

            const subject = document.getElementById('emailSubject').value.trim();
            if (!subject) {
                showToast("Defina o assunto global primeiro!");
                return;
            }

            const emails = contacts.map(c => c.email).join(',');
            // Em massa, o corpo personalizado é ignorado pelo mailto padrão (ele só aceita um body)
            // Por isso, deixamos o body em branco para você preencher no seu Gmail/Outlook
            const mailto = `mailto:?bcc=${encodeURIComponent(emails)}&subject=${encodeURIComponent(subject)}`;
            
            window.location.href = mailto;
            showToast("Abrindo rascunho em massa...");
        }
    </script>
</body>
</html>
