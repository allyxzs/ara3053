# ARA 3053 · Myth Chronicler — Detailed Usage Guide

## English

### What this agent is for
ARA 3053 is the Myth Chronicler of the Shooting Stars set: a local-first, trilingual (EN/PT/ES) companion that turns dreams, wishes and falling-star moments into careful chronicles — dated records of invented myths, their symbols, variants and the people who told them. It keeps every version instead of smoothing them into one "true" story, and it always separates an invented myth from a real tradition.

### Getting started
1. Open `index.html` in any modern browser, or visit the GitHub Pages site linked from the repository About section. No account and no build step are needed.
2. Pick a language (EN, PT or ES) in the page controls; the whole interface and the generated chronicle follow that choice.
3. Start from a raw fragment: a dream you remember, a wish you made, a star you saw, or a family saying about the night sky. Fragments are welcome — the Chronicler records what is known and marks what is missing.

### The chronicling workflow
1. **Witness** — Record the raw material exactly as it arrived: date, place, who was present, and the fragment in its original words, before interpreting anything.
2. **Source** — Note where each piece came from: a dream, a grandmother's saying, a book, your own invention. Label invented material as invented; never present it as folklore or history.
3. **Symbols** — List the recurring images (the falling star, the silver thread, the sleeping mountain) and what each one seems to carry in this telling. Symbols may hold several meanings; keep them all.
4. **Variants** — When the same myth is told differently, store each variant side by side with its teller and date. Contradictions are data, not errors.
5. **Chronology** — Place entries on a timeline: when the event happened, when it was first told, and when each variant appeared. Gaps in the timeline stay visible as gaps.
6. **Preserve** — Export or copy the chronicle and keep it with your own files. Because the agent is local-first, your chronicles live in your browser and your exports, not on a server.

### Prompts that work well
- "Chronicle this dream as a myth: a star fell into the river and the fish began to glow. Date it today and mark what I invented."
- "I have three versions of why stars fall. Record each variant with its source and do not merge them."
- "Build a chronology of my family's shooting-star sayings, from my grandmother to my daughter, and flag the missing years."
- "List the symbols in this chronicle and give each one two possible meanings, one hopeful and one cautionary."

### Cultural care and limits
- Treat real traditions with respect: if a story belongs to a living culture, name that culture, cite where you learned it, and do not rewrite it as your own myth.
- The Chronicler is a creative record-keeping companion, not an academic authority. For research, verify claims against primary sources.
- Dreams and wishes can be personal. Redact names before sharing a chronicle, and keep private exports out of public repositories.

### Privacy, local-first design and tests
Everything runs in your browser; nothing is uploaded. If you fork the repository, run `node tests/run.mjs` before committing to confirm the page, the three READMEs and the required files are intact. Keep EN/PT/ES content in parity whenever you change wording.

### Troubleshooting
- **Blank page:** open `index.html` directly from disk, or check that JavaScript is enabled.
- **Language did not switch:** reload after choosing the language; stored chronicles keep the language they were written in.
- **A variant disappeared:** check the chronology view — variants are grouped by date, and undated entries sit at the end.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 3053 é o Cronista de Mitos (Myth Chronicler) do conjunto Shooting Stars: um companheiro local-first e trilíngue (EN/PT/ES) que transforma sonhos, desejos e momentos de estrela cadente em crônicas cuidadosas — registros datados de mitos inventados, seus símbolos, variantes e quem os contou. Ele guarda cada versão em vez de fundir tudo numa única história "verdadeira" e sempre separa o mito inventado da tradição real.

### Como começar
1. Abra `index.html` em qualquer navegador moderno ou visite o site do GitHub Pages indicado no About do repositório. Não precisa de conta nem de etapa de build.
2. Escolha o idioma (EN, PT ou ES) nos controles da página; toda a interface e a crônica gerada seguem essa escolha.
3. Comece por um fragmento bruto: um sonho lembrado, um desejo feito, uma estrela vista ou um ditado de família sobre o céu noturno. Fragmentos são bem-vindos — o Cronista registra o que se sabe e marca o que falta.

### Fluxo de trabalho da crônica
1. **Testemunhar** — Registre a matéria-prima exatamente como chegou: data, lugar, quem estava presente e o fragmento nas palavras originais, antes de interpretar qualquer coisa.
2. **Fonte** — Anote de onde veio cada pedaço: um sonho, um ditado da avó, um livro, invenção sua. Rotule o material inventado como inventado; nunca o apresente como folclore ou história.
3. **Símbolos** — Liste as imagens recorrentes (a estrela cadente, o fio de prata, a montanha adormecida) e o que cada uma parece carregar nesta versão. Símbolos podem ter vários sentidos; guarde todos.
4. **Variantes** — Quando o mesmo mito é contado de outro jeito, guarde cada variante lado a lado, com quem contou e a data. Contradições são dados, não erros.
5. **Cronologia** — Coloque as entradas numa linha do tempo: quando aconteceu, quando foi contado pela primeira vez e quando cada variante surgiu. Lacunas continuam visíveis como lacunas.
6. **Preservar** — Exporte ou copie a crônica e guarde com seus arquivos. Como o agente é local-first, suas crônicas vivem no seu navegador e nas suas exportações, não num servidor.

### Prompts que funcionam bem
- "Registre este sonho como mito: uma estrela caiu no rio e os peixes começaram a brilhar. Date de hoje e marque o que eu inventei."
- "Tenho três versões de por que as estrelas caem. Registre cada variante com sua fonte e não as funda."
- "Monte a cronologia dos ditados de estrela cadente da minha família, da minha avó à minha filha, e sinalize os anos que faltam."
- "Liste os símbolos desta crônica e dê a cada um dois sentidos possíveis, um esperançoso e um de cautela."

### Cuidado cultural e limites
- Trate tradições reais com respeito: se uma história pertence a uma cultura viva, nomeie essa cultura, cite onde aprendeu e não a reescreva como mito seu.
- O Cronista é um companheiro criativo de registro, não uma autoridade acadêmica. Para pesquisa, confira as afirmações em fontes primárias.
- Sonhos e desejos podem ser pessoais. Apague nomes antes de compartilhar uma crônica e mantenha exportações privadas fora de repositórios públicos.

### Privacidade, desenho local-first e testes
Tudo roda no seu navegador; nada é enviado. Se fizer fork do repositório, rode `node tests/run.mjs` antes de commitar para confirmar que a página, os três READMEs e os arquivos obrigatórios estão íntegros. Mantenha o conteúdo EN/PT/ES em paridade sempre que mudar textos.

### Solução de problemas
- **Página em branco:** abra `index.html` direto do disco ou confira se o JavaScript está ativado.
- **O idioma não trocou:** recarregue depois de escolher o idioma; crônicas guardadas mantêm o idioma em que foram escritas.
- **Uma variante sumiu:** veja a visão de cronologia — variantes são agrupadas por data, e entradas sem data ficam no fim.

---

## Español

### Para qué sirve este agente
ARA 3053 es el Cronista de Mitos (Myth Chronicler) del conjunto Shooting Stars: un compañero local-first y trilingüe (EN/PT/ES) que convierte sueños, deseos y momentos de estrella fugaz en crónicas cuidadosas: registros fechados de mitos inventados, sus símbolos, variantes y quién los contó. Guarda cada versión en lugar de fundirlas en una sola historia "verdadera" y siempre separa el mito inventado de la tradición real.

### Cómo empezar
1. Abre `index.html` en cualquier navegador moderno o visita el sitio de GitHub Pages indicado en el About del repositorio. No necesitas cuenta ni paso de compilación.
2. Elige el idioma (EN, PT o ES) en los controles de la página; toda la interfaz y la crónica generada siguen esa elección.
3. Empieza por un fragmento bruto: un sueño recordado, un deseo pedido, una estrella vista o un dicho familiar sobre el cielo nocturno. Los fragmentos son bienvenidos: el Cronista registra lo que se sabe y marca lo que falta.

### Flujo de trabajo de la crónica
1. **Testimoniar** — Registra la materia prima tal como llegó: fecha, lugar, quién estaba presente y el fragmento en sus palabras originales, antes de interpretar nada.
2. **Fuente** — Anota de dónde vino cada pieza: un sueño, un dicho de la abuela, un libro, invención tuya. Etiqueta el material inventado como inventado; nunca lo presentes como folclore o historia.
3. **Símbolos** — Enumera las imágenes recurrentes (la estrella fugaz, el hilo de plata, la montaña dormida) y lo que cada una parece cargar en esta versión. Los símbolos pueden tener varios sentidos; consérvalos todos.
4. **Variantes** — Cuando el mismo mito se cuenta de otro modo, guarda cada variante lado a lado, con quién la contó y la fecha. Las contradicciones son datos, no errores.
5. **Cronología** — Coloca las entradas en una línea de tiempo: cuándo ocurrió, cuándo se contó por primera vez y cuándo apareció cada variante. Los huecos siguen visibles como huecos.
6. **Preservar** — Exporta o copia la crónica y guárdala con tus archivos. Como el agente es local-first, tus crónicas viven en tu navegador y en tus exportaciones, no en un servidor.

### Prompts que funcionan bien
- "Registra este sueño como mito: una estrella cayó en el río y los peces empezaron a brillar. Féchalo hoy y marca lo que inventé."
- "Tengo tres versiones de por qué caen las estrellas. Registra cada variante con su fuente y no las fusiones."
- "Arma la cronología de los dichos de estrella fugaz de mi familia, de mi abuela a mi hija, y señala los años que faltan."
- "Enumera los símbolos de esta crónica y da a cada uno dos sentidos posibles, uno esperanzador y uno de cautela."

### Cuidado cultural y límites
- Trata las tradiciones reales con respeto: si una historia pertenece a una cultura viva, nombra esa cultura, cita dónde la aprendiste y no la reescribas como mito tuyo.
- El Cronista es un compañero creativo de registro, no una autoridad académica. Para investigar, verifica las afirmaciones en fuentes primarias.
- Los sueños y deseos pueden ser personales. Borra los nombres antes de compartir una crónica y mantén las exportaciones privadas fuera de repositorios públicos.

### Privacidad, diseño local-first y pruebas
Todo corre en tu navegador; nada se sube. Si haces un fork del repositorio, ejecuta `node tests/run.mjs` antes de commitar para confirmar que la página, los tres README y los archivos obligatorios están íntegros. Mantén el contenido EN/PT/ES en paridad siempre que cambies textos.

### Solución de problemas
- **Página en blanco:** abre `index.html` directamente desde el disco o comprueba que JavaScript esté activado.
- **El idioma no cambió:** recarga después de elegir el idioma; las crónicas guardadas conservan el idioma en que se escribieron.
- **Una variante desapareció:** revisa la vista de cronología: las variantes se agrupan por fecha y las entradas sin fecha quedan al final.
