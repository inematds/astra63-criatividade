# Por que a fila cresce? · Simule antes de ela acontecer

[![Por que a fila cresce? Chegam 6, saem 4: 20 esperando em 10 minutos](guia/assets/banner.jpg)](https://inematds.github.io/astra63-criatividade/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Uma simulação simples para quem atende pessoas, pedidos ou mensagens e quer saber quantos vão ficar esperando. Você escolhe quantos chegam e quantos são atendidos por minuto e vê a fila crescer em dez minutos. O material traz também três testes que mostram se a conta de uma simulação fecha e um pedido pronto para a sua IA simular a sua fila. Para usar, basta um navegador; para a sua fila, a IA que você já tem. Faz parte da série do INEMA sobre o GPT-6.3 Astra, a IA da OpenAI.

## 📖 Guia de uso

Guia completo: **https://inematds.github.io/astra63-criatividade/guia/**

Abrir a simulação no navegador: https://inematds.github.io/astra63-criatividade/kit/

## 🎬 Vídeo

[![20 pedidos parados em 10 minutos. Por quê? (36 s, fala em português)](videos/astra63-2s.jpg)](https://inematds.github.io/astra63-criatividade/videos/)

**[20 pedidos parados em 10 minutos. Por quê? (36 s, fala em português)](https://inematds.github.io/astra63-criatividade/videos/)**

## Comece colando este pedido na sua IA

```text
Quero simular a fila do meu atendimento e saber se a conta está certa.

1. Pergunte quantos pedidos ou pessoas chegam e quantos eu consigo atender, no mesmo período, e por quanto tempo dura o meu pico. Espere a minha resposta.
2. Antes de usar os meus números, faça três testes de dez minutos e mostre o resultado de cada um:
   a) chegam 6 e atendo 4 por minuto: 40 atendidos e 20 na fila;
   b) chegam 6 e atendo até 8 por minuto: 60 atendidos e 0 na fila;
   c) chegam 0 e atendo até 12 por minuto: 0 atendidos e 0 na fila.
   Se algum der diferente, corrija a conta antes de seguir.
3. Faça a tabela da minha fila, período por período: chegaram, atendidos e quem ficou esperando. A sobra passa para o período seguinte.
4. Confira no fim se atendidos mais fila é igual ao total que chegou. Mostre a soma.
5. Diga a partir de quantos atendimentos a fila para de crescer e quantos ficam parados se eu puser gente a mais.
6. Termine com o que esta conta não considera, como gente chegando em grupo ou desistindo.
Escreva em linguagem simples.
```

## Limites

- Chega a mesma quantidade em todo minuto. Fila de verdade tem pico, demora e desistência.
- A simulação aceita de 0 a 12 por minuto e dura dez minutos.
- O movimento em três dimensões é só visual. Ele não muda a conta.

## Quanto custa

O guia e o kit são gratuitos. A simulação abre no navegador, sem conta e sem cobrança por uso. Para montar a conta da sua fila, você cola o pedido na IA de conversa que já usa, e isso conta no limite do seu plano. Se o plano for pago, confira o preço no site oficial.

- **🧠 IA:** Sua IA pergunta os seus números, faz os três testes e monta a tabela da sua fila. Isso gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** A simulação roda inteira no seu navegador: soma a sobra de cada minuto e desenha a fila. Não chama IA e não gasta nada.

## O que vem no kit

Este kit serve para você ver quantas pessoas ou pedidos ficam esperando no seu atendimento e conferir se a conta da simulação fecha. Para isso, você recebe:

**As peças principais**

- **[Simulação da fila](kit/index.html)**: mostra a fila em bolinhas durante dez minutos simulados, com os números de chegada e atendimento que você escolhe, de 0 a 12.
- **[Pedido pronto para a sua IA](README.md)**: pede à sua IA que pergunte os seus números, faça três testes e monte a tabela com quem ficou na fila ao fim de cada período.
- **[Os 3 testes da conta](guia/index.html)**: mostram o resultado certo de três casos, para você achar sobra que some, pedido inventado ou fila negativa.

**O que vem junto**

- **[Playbook para construir do zero](PLAYBOOK.md)**: ensina a montar a simulação numa pasta vazia, com o código completo, um pedido para a IA e os testes.
- **[Vídeo curto com legenda](videos/index.html)**: explica em 36 segundos, com fala em português, por que a fila cresce e como uma conta inventa 20 pedidos.

---

## Instalação técnica

Pré-requisitos: um navegador e, para rodar localmente, `git` e Python 3. Não usa chave de API.

```sh
git clone https://github.com/inematds/astra63-criatividade.git
cd astra63-criatividade
python3 -m http.server 8091 --bind 127.0.0.1
```

Abra http://127.0.0.1:8091/kit/

| Arquivo | O que é |
|---|---|
| `kit/index.html` | a simulação: chegadas, atendimento, fila e câmera |
| `guia/` | esta explicação em três idiomas |

Teste: simule os três casos e compare.

| Chegam | Atende | Esperado em 10 minutos |
|---|---|---|
| 6 | 4 | 40 atendidos + 20 na fila |
| 6 | 8 | 60 atendidos + 0 na fila |
| 0 | 12 | 0 atendidos + 0 na fila |

## O processo, do início ao fim

1. 🧠 Escolher quantos chegam e quantos são atendidos · `kit/index.html`
2. ⚙️ Somar a sobra de cada minuto, sem deixar a fila negativa · mesma página
3. ⚙️ Conferir se atendidos mais fila é igual ao que chegou · tabela de teste acima
4. 🤖 Simular a sua fila com a sua IA · pedido acima
5. 🧠 Contar o seu pico de verdade e comparar

Construir do zero: [PLAYBOOK](PLAYBOOK.md) · Sobre o modelo: [anúncio da OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
