# El cerebro de tu agente

Es la skill del reel. Te ayuda a escribir las instrucciones de tu agente de atención por WhatsApp y a probarlo en el
mismo chat, sin instalar nada raro y sin conectar tu WhatsApp.

Funciona así.

1. Claude te hace unas pocas preguntas sobre tu negocio. Dónde atiendes, qué vendes y a cuánto, tus horarios, cómo agendas,
   qué no debe contestar nunca, cuándo te pasa la conversación y con qué tono habla.
2. Con eso escribe las instrucciones de tu agente, en un archivo `instrucciones-de-mi-agente.md` o en un bloque para
   copiar.
3. Lo pruebas. Tú escribes como si fueras un cliente y Claude te contesta como lo haría tu agente, con mensajes cortos como
   en WhatsApp. Cuando termines, escribe "salir de la prueba". Si algo no te gustó, pídele que lo ajuste y vuelve a probar.
4. Al final te quedas con las instrucciones listas para pegar en un Proyecto de ChatGPT, en un GPT personalizado o en
   un Proyecto de Claude para seguir probándolo ahí.

Si todavía no tienes negocio o solo quieres ver cómo se porta, tranquilo, escribe "usa el ejemplo". Trae una clínica de nutrición
inventada con cuatro sedes, precios distintos en cada una y temas médicos que el agente no toca. Prueba a pedirle un
precio sin decir la ciudad, a agendar, a preguntarle una dosis y a mandarle un comprobante.

## Cómo instalarlo

Hay tres caminos. Elige el tuyo.

### Si usas Claude Code

Pégale a Claude el link de este repositorio y dile que lo instale.

```
Instala la skill de https://github.com/andycruz47/cerebro-de-tu-agente
```

La skill vive en `.claude/skills/cerebro-de-tu-agente/`. Después escríbele "arma el cerebro de mi agente".

### Si usas Claude en la web o en la app de escritorio

1. Descarga `cerebro-de-tu-agente.zip` de este repositorio. No lo descomprimas.
2. En Claude, entra a Configuración, luego Capacidades y activa "Code execution and file creation".
3. Ve a Customize, luego Skills, toca el "+" y elige "Upload a skill". Sube el zip. Si ves la interfaz nueva, el camino
   es Plugins, luego Add, luego "Upload plugin".
4. Abre un chat nuevo y escribe "arma el cerebro de mi agente".

Funciona en los planes Free, Pro, Max, Team y Enterprise. En la app de escritorio es el mismo menú de Configuración.

### Si usas ChatGPT

ChatGPT no tiene skills, así que te dejé todo en una sola instrucción. Abre `instrucciones-para-chatgpt.md`, copia el
bloque y pégalo en las instrucciones de un Proyecto o de un GPT personalizado. Después abre un chat ahí y escribe "hola".

## Lo que no hace

No conecta tu WhatsApp ni le escribe a nadie. Aquí escribes y pruebas las instrucciones, que es la parte que más se
piensa. Que el agente conteste a tus clientes de verdad, con tu agenda y tus pagos, ya es montarlo y conectarlo.

Y ten cuidado con dos cosas.

- Para probar no hace falta usar datos de tus clientes. Usa nombres inventados.
- Lo que contesta en la prueba depende de lo que le enseñes. Revisa bien los precios y los temas que no debe tocar
  antes de ponerlo frente a un cliente.

Si quieres esto conectado a tu WhatsApp de verdad, el link está en mi bio, o entra a andycruzh.com y te lo dejo listo.
