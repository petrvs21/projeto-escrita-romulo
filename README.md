# projeto-escrita-romulo
Site de leitura e escrita da escola Jornalista Rômulo Maiorana 
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal de Escrita - Colégio Rômulo</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; margin: 0; display: flex; height: 100vh; background: #f0f2f5; }
        nav { width: 220px; background: #1a2a3a; color: white; padding: 20px; display: flex; flex-direction: column; }
        .logo-escola { background: #3498db; width: 60px; height: 60px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-weight: bold; margin-bottom: 20px; font-size: 12px; text-align: center; }
        nav h1 { font-size: 1.1rem; border-bottom: 1px solid #34495e; padding-bottom: 10px; }
        nav ul { list-style: none; padding: 0; }
        nav li { padding: 12px 10px; cursor: pointer; border-radius: 5px; transition: 0.3s; }
        nav li:hover { background: #34495e; color: #3498db; }
        main { flex: 1; padding: 30px; overflow-y: auto; }
        .topo { display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px; background: white; padding: 20px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
        .btn-publicar { background: #27ae60; color: white; border: none; padding: 12px 20px; border-radius: 8px; cursor: pointer; font-weight: bold; }
        .feed { display: grid; gap: 20px; }
        .card { background: white; padding: 25px; border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); border-left: 5px solid #3498db; }
        .autor-info { font-weight: bold; color: #2c3e50; margin-bottom: 10px; }
        .data-post { font-size: 0.8rem; color: #999; margin-top: 15px; display: block; }
    </style>
</head>
<body>

    <nav>
        <div class="logo-escola">LOGO<br>RÔMULO</div>
        <h1>Portal Literário</h1>
        <ul>
            <li>🏠 Início</li>
            <li>📚 Biblioteca</li>
        </ul>
    </nav>

    <main>
        <div class="topo">
            <div>
                <h2 style="margin:0">Mural do Rômulo</h2>
                <small>Escrita Colaborativa</small>
            </div>
            <button class="btn-publicar" id="btnPublicar">+ Escrever Texto</button>
        </div>

        <div id="feed-historias" class="feed">
            <p>Carregando histórias...</p>
        </div>
    </main>

    <!-- CÉREBRO CONECTADO AO FIREBASE -->
    <script type="module">
        import { initializeApp } from "https://gstatic.com";
        import { getFirestore, collection, addDoc, getDocs, query, orderBy } from "https://gstatic.com";

        // --- CONFIGURAÇÃO DO FIREBASE (SUBSTITUA AQUI) ---
        const firebaseConfig = {
            apiKey: "COLE_AQUI",
            authDomain: "COLE_AQUI",
            projectId: "COLE_AQUI",
            storageBucket: "COLE_AQUI",
            messagingSenderId: "COLE_AQUI",
            appId: "COLE_AQUI"
        };
        // ------------------------------------------------

        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);

        // Carregar do Banco de Dados
        async function carregarFeed() {
            const feed = document.getElementById('feed-historias');
            const q = query(collection(db, "historias"), orderBy("data", "desc"));
            const querySnapshot = await getDocs(q);
            
            feed.innerHTML = '';
            querySnapshot.forEach((doc) => {
                const h = doc.data();
                feed.innerHTML += `
                    <div class="card">
                        <div class="autor-info">👤 ${h.autor}</div>
                        <h3>${h.titulo}</h3>
                        <p>${h.texto}</p>
                        <span class="data-post">📅 ${h.data}</span>
                    </div>
                `;
            });
        }

        // Publicar no Banco de Dados
        document.getElementById('btnPublicar').onclick = async function() {
            const nome = prompt("Seu nome:");
            const titulo = prompt("Título:");
            const texto = prompt("Texto:");

            if(nome && titulo && texto) {
                await addDoc(collection(db, "historias"), {
                    autor: nome,
                    titulo: titulo,
                    texto: texto,
                    data: new Date().toLocaleString('pt-BR')
                });
                carregarFeed();
            }
        };

        carregarFeed();
    </script>
</body>
</html>
