# 🏙️ Brasília Participa

Portal de participação cidadã onde moradores do Distrito Federal registram problemas urbanos, apoiam causas e acompanham as soluções em um mapa e um dashboard.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?logo=mongodb&logoColor=white)

## ✨ Funcionalidades

- 📝 **Registro de demandas** em 3 etapas, com foto e ponto exato no mapa
- 🗺️ **Mapa interativo** com pinos por status e categoria
- 🔎 **Busca e filtros** por status, categoria e região administrativa
- 👍 **Apoio a causas**, um por pessoa
- 📊 **Dashboard** com indicadores, ranking de regiões e evolução mensal
- 🏅 **Perfil com conquistas** para quem participa
- 🌗 Tema claro e escuro, layout responsivo e navegação por teclado

## 🧱 Arquitetura

| Camada | Onde | Papel |
|---|---|---|
| Páginas | `*.html`, `js/pages/` | Telas e interações |
| Interface | `js/ui/` | Componentes, layout e mapa |
| Regras e dados | `js/core/` | Regras de negócio e acesso aos dados |
| API | `server.js`, `server/app.js` | API REST com Express |
| Banco | MongoDB Atlas | Demandas, usuários, sessões e apoios |

- As regras de negócio são as mesmas no navegador e no servidor.
- Sem o servidor, o site continua funcionando com `localStorage`.
- Senhas são guardadas com hash e o texto digitado é escapado antes de ir para a tela.

## 🚀 Como executar

Requer Node.js 18 ou superior.

```bash
git clone https://github.com/Liipez/Brasilia-Participa.git
cd Brasilia-Participa
npm install
```

Copie `.env.example` para `.env`, preencha `MONGODB_URI` com a sua conexão do MongoDB Atlas e rode:

```bash
npm start
```

Acesse `http://localhost:3000`.

> Sem banco de dados? Abra o `index.html` no navegador.

## 🧪 Testes

```bash
npm test
```

20 testes cobrindo regras de negócio, camada de dados e API, sem precisar de internet.


## 🎓 Contexto

Projeto acadêmico em equipe do curso de Engenharia de Software (UniCEPLAC), sob orientação do Prof. Hudson Neves. A documentação foi feita por outros integrantes. 
