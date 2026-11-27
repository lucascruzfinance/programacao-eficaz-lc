# Get-It: anotações com Flask e SQLite

<img src="http://3.130.178.228/progeficaz/Projeto1/svg/lucascruzfinance/programacao-eficaz-lc" alt="Status da entrega" width="100%" height="300px"/>

**[Português](#português) · [English](#english)**

## Português

Aplicação web de anotações feita no **Projeto 1 da disciplina Programação Eficaz** (Ciência da Computação,
Insper, ago/2026). O servidor é em Flask, e as anotações ficam gravadas em SQLite.

### Funcionalidades

- Criar, editar e apagar anotações.
- Marcar e desmarcar anotações como favoritas.
- Persistência em SQLite: a tabela é criada na primeira execução (`utils.init_db()`).

### Rotas

| Rota | Método | O que faz |
|---|---|---|
| `/` | GET | Lista as anotações |
| `/submit` | POST | Cria uma anotação |
| `/update/<id>` | GET | Abre a página de edição |
| `/update` | POST | Salva a edição |
| `/delete/<id>` | GET | Apaga a anotação |
| `/favorite/<id>` | GET | Marca ou desmarca como favorita |

### Estrutura

| Arquivo | Papel |
|---|---|
| `servidor.py` | Rotas do Flask |
| `views.py` | Monta cada página a partir dos templates |
| `utils.py` | Acesso ao SQLite e leitura dos templates |
| `static/` | CSS, JavaScript e templates HTML |

### Como rodar

```bash
pip install flask
python servidor.py
```

Abra http://127.0.0.1:5000.

## English

A note-taking web app built for **Project 1 of the Effective Programming course** (Computer Science, Insper,
Aug/2026). Flask server with SQLite persistence: create, edit, delete and favorite notes. Run it with
`pip install flask` and `python servidor.py`, then open http://127.0.0.1:5000.
