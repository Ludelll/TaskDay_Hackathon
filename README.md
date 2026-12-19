# Taskday

<img src="assets/taskday.jpg" alt="Tela inicial do Taskday com a lista de tarefas do dia e o pet Anakin" width="100%">

Quebrador de tarefas com IA, feito em um dia no Hackajunior. Ficou em 2º lugar, e o pitch final foi na sede da QI Tech.

[Mais no meu portfólio](https://lucas-delmirio-cyber.vercel.app/)

## O problema

Tarefa grande demais trava. "Estudar pro TCC" ou "arrumar o quarto" parecem impossíveis de começar, principalmente para quem tem TDAH. O Taskday pega essa tarefa e devolve passos pequenos o bastante para fazer agora.

## Como funciona

1. Você digita a tarefa. O app manda para o Gemini (`gemini-2.5-flash`), que devolve de 2 a 4 passos em JSON, cada um valendo de 5 a 20 moedas.
2. A tarefa original vira a "main quest" no topo, com um botão que abre o Google Agenda com ela já preenchida.
3. Cada passo concluído rende moedas. Com 20 moedas você compra a fantasia de Drácula para o Anakin, o gato em pixel art do app.
4. Moedas e fantasia ficam salvas no `localStorage`.

Se a pessoa digita "oi", "teste" ou algo com menos de 3 letras, o gato reclama e a IA nem é chamada. Se a API falha, o app mostra dois passos genéricos para a pessoa não ficar sem nada.

## Stack

HTML, CSS e JavaScript puro, sem framework. API do Gemini para gerar os passos.

## O que eu fiz

A ideia, o código e o pitch final.

## Como rodar

```bash
git clone https://github.com/Ludelll/TaskDay_Hackathon.git
cd TaskDay_Hackathon
cp config.example.js config.js   # cole sua chave do Gemini em API_KEY
python -m http.server 8000       # abra http://localhost:8000
```

O `config.js` está no `.gitignore`. Como é um projeto de hackathon, a chave vai para o navegador. Use uma chave de teste com limite de uso.
