# ¿Por qué crece la fila? · Simúlala antes de que se forme

[![¿Por qué crece la fila? Llegan 6, salen 4: 20 quedan esperando en 10 minutos](guia/assets/banner-es.jpg)](https://inematds.github.io/astra63-criatividade/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Una simulación sencilla para quienes atienden a personas, procesan pedidos o responden mensajes y quieren saber cuántos quedarán esperando. Tú eliges cuántos llegan y a cuántos puedes atender por minuto y ves cómo crece la fila en diez minutos. El material también incluye tres pruebas para comprobar si las cuentas de la simulación cuadran y una instrucción lista para pegar en tu IA y simular tu propia fila. Para usar la simulación, solo necesitas un navegador. Para simular tu propia fila, usa la IA que ya tienes. Forma parte de la serie del INEMA sobre GPT-6.3 Astra, la IA de OpenAI.

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/astra63-criatividade/guia/es/**

Abre la simulación en el navegador: https://inematds.github.io/astra63-criatividade/kit/

La interfaz del kit está en portugués, incluidos los botones y las opciones.

## 🎬 Video

[![20 pedidos parados en 10 minutos. ¿Por qué? (36 s, voz en portugués)](videos/astra63-2s.jpg)](https://inematds.github.io/astra63-criatividade/videos/)

**[20 pedidos parados en 10 minutos. ¿Por qué? (36 s, voz en portugués)](https://inematds.github.io/astra63-criatividade/videos/)**

## Empieza pegando esta instrucción en tu IA

```text
Quiero simular la fila de mi servicio y saber si el cálculo es correcto.

1. Pregúntame cuántos pedidos o personas llegan, cuántos puedo atender en ese mismo período y cuánto dura el momento de mayor demanda. Espera mi respuesta.
2. Antes de usar mis números, haz tres pruebas de diez minutos y muestra el resultado de cada una:
   a) llegan 6 y atiendo 4 por minuto: 40 atendidos y 20 en la fila;
   b) llegan 6 y atiendo hasta 8 por minuto: 60 atendidos y 0 en la fila;
   c) llegan 0 y atiendo hasta 12 por minuto: 0 atendidos y 0 en la fila.
   Si algún resultado es distinto, corrige el cálculo antes de seguir.
3. Haz una tabla de mi fila. Para cada período, muestra cuántos llegaron, cuántos fueron atendidos y cuántos quedaron esperando. Quienes sigan en la fila pasan al período siguiente.
4. Al final, comprueba que la suma de los atendidos y los que siguen en la fila sea igual al total de llegadas. Muestra la suma.
5. Dime cuántos necesito atender para que la fila deje de crecer y cuántas personas del equipo quedarían sin atender a nadie si agrego más personal.
6. Termina indicando qué queda fuera del cálculo, como las personas que llegan en grupo o se van antes de que las atiendan.
Escribe con palabras sencillas.
```

## Límites

- Cada minuto llega la misma cantidad. En una fila real hay picos de demanda, demoras y personas que se van antes de que las atiendan.
- La simulación admite valores de 0 a 12 por minuto y dura diez minutos.
- El movimiento en tres dimensiones es solo visual. No cambia el cálculo.

## Cuánto cuesta

La guía y el kit son gratuitos. La simulación se abre en el navegador, sin cuenta y sin cobro por uso. Para hacer el cálculo de tu fila, pegas la instrucción en la IA conversacional que ya usas, y eso cuenta en el límite de tu plan. Si el plan es de pago, revisa el precio en el sitio oficial.

- **🧠 IA:** Tu IA te pregunta tus números, hace las tres pruebas y arma la tabla de tu fila. Eso consume el límite de tu plan.
- **⚙️ Programa, sin IA:** La simulación corre completa en tu navegador: suma lo que sobra de cada minuto y dibuja la fila. No llama a ninguna IA y no consume nada.

## Qué incluye el kit

Este kit te ayuda a ver cuántas personas o pedidos quedan en espera y a comprobar que la cuenta de la simulación cuadre. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Simulación de la fila](kit/index.html)**: muestra con círculos cómo cambia la fila durante diez minutos simulados. Tú eliges cuántos pedidos llegan y cuántos puedes atender por minuto, de 0 a 12.
- **[Instrucción lista para usar con tu IA](README.es.md)**: le pide a tu IA que te pregunte tus números, haga tres pruebas y arme una tabla con cuántos pedidos quedan en la fila al final de cada minuto.
- **[Las 3 pruebas del cálculo](guia/index.html)**: muestran el resultado correcto de tres casos para que detectes si desaparecen pedidos en espera, aparecen pedidos que nunca llegaron o la fila baja de cero.

**Qué más incluye**

- **[Playbook para construir la simulación desde cero](PLAYBOOK.es.md)**: te enseña a armar la simulación en una carpeta vacía, con el código completo, una instrucción para tu IA y las pruebas.
- **[Video corto con subtítulos](videos/index.html)**: explica en 36 segundos, con narración en portugués, por qué crece la fila y cómo un cálculo puede inventar 20 pedidos.

---

## Instalación técnica

Necesitas un navegador y, si quieres ejecutar la simulación en tu equipo, `git` y Python 3. No necesitas una clave de API.

```sh
git clone https://github.com/inematds/astra63-criatividade.git
cd astra63-criatividade
python3 -m http.server 8091 --bind 127.0.0.1
```

Abre http://127.0.0.1:8091/kit/

| Archivo | Qué es |
|---|---|
| `kit/index.html` | la simulación (en portugués), con llegadas, atención, fila y cámara |
| `guia/` | esta explicación en tres idiomas |

Para probarla, simula los tres casos y compara los resultados.

| Llegan por minuto | Capacidad de atención por minuto | Resultado esperado en 10 minutos |
|---|---|---|
| 6 | 4 | 40 atendidos + 20 en la fila |
| 6 | 8 | 60 atendidos + 0 en la fila |
| 0 | 12 | 0 atendidos + 0 en la fila |

## El proceso, de principio a fin

1. 🧠 Elige cuántos llegan y a cuántos puedes atender · `kit/index.html`
2. ⚙️ Actualiza la fila cada minuto con las llegadas y las atenciones, sin dejar que baje de cero · misma página
3. ⚙️ Comprueba que la suma de los atendidos y los que siguen en la fila sea igual al total de llegadas · tabla de prueba de arriba
4. 🤖 Simula tu fila con tu IA · instrucción de arriba
5. 🧠 Cuenta cuántos llegan durante tu pico real de demanda y compara los resultados

Para construir la simulación desde cero, consulta el [PLAYBOOK](PLAYBOOK.es.md) · Para conocer el modelo, consulta el [anuncio de OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
