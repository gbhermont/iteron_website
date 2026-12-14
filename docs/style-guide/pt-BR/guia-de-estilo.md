# Guia de Estilo ITERON

**Versão:** 0.1 (rascunho para validação)
**Idioma:** Português (Brasil). Versão em inglês: [`../en/style-guide.md`](../en/style-guide.md)
**Tokens de design:** [`../tokens.json`](../tokens.json)

---

## 0. Sobre este guia

### 0.1 Para que serve
Este guia define como o ITERON se apresenta ao público: site, redes sociais, apresentações, documentos e qualquer outro canal. O objetivo é que qualquer integrante consiga produzir material coerente, legível e acessível sem depender de um designer.

### 0.2 Como ler
- As regras usam **DEVE** (obrigatório), **DEVERIA** (recomendado) e **PODE** (opcional).
- Cada regra de interface vem de um princípio de IHC (Interação Humano-Computador), citado entre colchetes, por exemplo **[N4]** = heurística 4 de Nielsen. A seção 1 lista as siglas.
- Os valores de cor, tamanho e espaçamento estão em `tokens.json`. Em caso de divergência, o `tokens.json` vale.
- Valores marcados com **(proposto)** são sugestões ainda não validadas pela equipe. A seção 6.3 reúne as pendências.

### 0.3 Base deste rascunho
Foram usados: os quatro arquivos de logo oficiais, os textos publicados no LinkedIn do projeto (que são os mesmos do Instagram) e o contraste medido por cálculo, conforme a fórmula do WCAG 2.2. Não houve acesso às imagens dos posts. A identidade foi inferida das logos e deve ser conferida pela equipe.

---

## 1. Fundamentos

### 1.1 Propósito, público e personalidade

**Propósito:** explorar, desenvolver e contribuir para o futuro da tecnologia aeroespacial brasileira. O projeto constrói um foguete propelido a hidrogênio, com resfriamento por bypass e pouso propulsivo vertical, e compartilha os dados dos experimentos com instituições parceiras.

**Públicos prioritários** (confirmar na seção 6.3):
1. Estudantes e possíveis novos integrantes.
2. Universidades e instituições parceiras.
3. Patrocinadores e apoiadores.
4. Imprensa e comunidade científica.

**Personalidade da marca** (confirmar):

| Traço | Significa | Não significa |
|---|---|---|
| Rigorosa | Informação técnica correta, com fonte | Texto hermético, cheio de jargão |
| Ambiciosa | Visão de futuro, linguagem de jornada | Promessa sem comprovação |
| Acessível | Explica antes de abreviar | Infantilizar o assunto |
| Colaborativa | Reconhece parceiros e pessoas | Texto impessoal |

### 1.2 Princípios de IHC adotados

Toda decisão visual, de texto e de interação deve poder ser justificada por pelo menos um destes princípios.

#### Heurísticas de Nielsen (10)

| Sigla | Heurística | Regra no ITERON | Como verificar |
|---|---|---|---|
| N1 | Visibilidade do estado do sistema | Todo envio, carregamento e agendamento mostra o estado atual (enviando, enviado, pendente de confirmação, erro). | Percorrer cada fluxo e confirmar que há feedback em até 1 s. |
| N2 | Correspondência com o mundo real | Usar termos do público. Explicar "bypass" e "pouso propulsivo" na primeira menção. Datas no formato do idioma. | Revisão de texto por alguém de fora da engenharia. |
| N3 | Controle e liberdade do usuário | Todo modal e menu fecha com `Esc`. Animações podem ser pausadas. O idioma pode ser trocado em qualquer página. | Teste de teclado. |
| N4 | Consistência e padrões | Um componente tem uma aparência e um comportamento. Mesmos termos em todos os canais (seção 3). | Revisão contra este guia. |
| N5 | Prevenção de erros | Campos com tipo e máscara corretos, restrições visíveis antes de preencher, confirmação antes de enviar agendamentos. | Teste com entradas inválidas. |
| N6 | Reconhecimento em vez de memorização | Rótulos sempre visíveis. Nunca usar só o placeholder como rótulo. Navegação igual em todas as páginas. | Inspeção visual. |
| N7 | Flexibilidade e eficiência | Atalhos de teclado nativos, link "Pular para o conteúdo", formulários com preenchimento automático. | Teste de teclado e de autofill. |
| N8 | Estética e design minimalista | Uma ação principal por tela. Sem elemento decorativo que compita com o conteúdo. | Teste dos 5 segundos (seção 6.2). |
| N9 | Ajudar a reconhecer, diagnosticar e corrigir erros | Mensagem de erro diz o que houve e como corrigir, em linguagem simples, junto ao campo. | Provocar cada erro. |
| N10 | Ajuda e documentação | FAQ curto e contato visível. Orientação onde a dúvida surge, não só em páginas separadas. | Teste com usuários. |

#### Princípios de Norman
- **Affordance e signifier:** o que é clicável parece clicável (botão com forma e rótulo, link sublinhado).
- **Feedback:** toda ação tem resposta visível, sonora ou textual.
- **Restrições:** impedir o caminho errado em vez de avisar depois.
- **Mapeamento:** a posição dos controles corresponde ao efeito (por exemplo, "Próximo" à direita, "Voltar" à esquerda).
- **Modelo conceitual:** o visitante deve entender, sem manual, que está solicitando um horário e que a equipe vai confirmar.

#### Leis e percepção
- **Gestalt (proximidade, similaridade, continuidade, figura e fundo):** itens relacionados ficam próximos e com o mesmo estilo. O espaço entre grupos é maior que o espaço dentro deles.
- **Lei de Fitts:** alvos de toque com no mínimo 44 × 44 px, com 8 px de espaço entre eles. Ações principais ficam em áreas fáceis de alcançar com o polegar no celular.
- **Lei de Hick:** no máximo 5 a 7 itens no menu principal. Progressão em etapas para tarefas longas.
- **Lei de Miller e carga cognitiva:** blocos de texto curtos, listas de até 7 itens, uma ideia por parágrafo.
- **Efeito estética-usabilidade:** um visual coerente aumenta a confiança. Isso não substitui a clareza.
- **Hierarquia visual:** tamanho, peso e contraste indicam a ordem de leitura. Só um elemento de maior destaque por tela.

#### Acessibilidade (WCAG 2.2, nível AA como mínimo)
Organizada por Perceptível, Operável, Compreensível e Robusto:
- **Perceptível:** contraste de texto de pelo menos 4,5:1 (3:1 para texto grande a partir de 24 px, ou 19 px em negrito). Componentes de interface e gráficos com pelo menos 3:1. Alternativa em texto para imagens. Legenda e transcrição para vídeo e áudio. Informação nunca só por cor.
- **Operável:** tudo funciona por teclado. Foco sempre visível. Sem conteúdo que pisque mais de 3 vezes por segundo. Movimento automático por mais de 5 s precisa de botão de pausa. Alvos de toque com no mínimo 44 px (a WCAG 2.2 exige 24 px, e adotamos 44 px como padrão interno).
- **Compreensível:** idioma da página declarado (`lang`). Rótulos e erros claros. Comportamento previsível. O idioma muda só quando a pessoa escolhe.
- **Robusto:** HTML semântico, atributos ARIA só quando o HTML nativo não resolve, compatível com leitores de tela.

#### Inclusão e idioma
- O site e os materiais existem em português (Brasil) e em inglês. Nenhum conteúdo importante existe só em um idioma sem aviso.
- Não presumir conhecimento técnico, conexão rápida ou tela grande.
- Respeitar as preferências do sistema: tema claro ou escuro, redução de movimento, tamanho de fonte.

---

## 2. Identidade visual

### 2.1 Logo

**O símbolo** é um foguete estilizado sob um arco que lembra uma órbita ou trajetória, com uma ponta menor abaixo. Transmite direção, ascensão e a ideia de "Iter" (jornada). O **wordmark** "ITERON" aparece em caixa alta, negrito e itálico.

**Arquivos disponíveis** (na raiz do repositório; deve-se movê-los para `assets/brand/`):

| Arquivo | Conteúdo | Quando usar |
|---|---|---|
| `Logo_Transparencia.png` | Símbolo + wordmark, amarelo, fundo transparente | Padrão em fundos escuros |
| `LogoPreta_1.png` | Símbolo + wordmark, preto, fundo transparente | Padrão em fundos claros e impressão em uma cor |
| `Logo_SomenteArte.png` | Só o símbolo, amarelo, fundo transparente | Avatar, ícone, favicon, marca d'água |
| `Logo.png` | Símbolo + wordmark, amarelo, fundo preto opaco | Quando o fundo preto deve vir junto, como em avatar quadrado |

**Regras**
1. **DEVE** usar o amarelo `#D4CD31` sobre fundos escuros e o preto sobre fundos claros. O amarelo sobre branco tem contraste de 1,67:1 e reprova.
2. **DEVE** respeitar a **área de respiro**: o espaço livre em volta do logo é igual à altura das letras do wordmark (aproximadamente 10% da altura do logo completo) **(proposto)**.
3. **Tamanho mínimo (proposto):** logo completo com 96 px de largura em tela e 25 mm em impressão. Somente o símbolo com 24 px em tela e 8 mm em impressão. Abaixo disso, usar só o símbolo.
4. **NÃO DEVE** esticar, girar, recolorir, aplicar sombra, contorno ou brilho, nem redigitar o wordmark com outra fonte.
5. **NÃO DEVE** colocar o logo sobre fotos sem controle de contraste. Aplicar uma sobreposição escura (mínimo 60% de opacidade) ou usar uma área sem textura.
6. **Avatar circular:** o símbolo ocupa quase toda a largura do arquivo, então o recorte circular corta o arco. Usar o símbolo com pelo menos 15% de margem interna.

**Versões vetoriais (SVG)** em `assets/brand/svg/`, geradas por vetorização dos PNGs oficiais (fidelidade de 99,65% de sobreposição de área). Cada uma existe em amarelo, preto e branco, e o recorte do viewBox é justo, sem área de respiro (aplicar a regra 2 no layout):

| Arquivo | Conteúdo |
|---|---|
| `iteron-logo-{yellow,black,white}.svg` | Símbolo + wordmark |
| `iteron-symbol-{yellow,black,white}.svg` | Só o símbolo |
| `iteron-logo-horizontal-{yellow,black,white}.svg` | Símbolo à esquerda, wordmark à direita (**proposta**: o wordmark mede 30% da altura do símbolo, com intervalo de 20%) |

Os SVGs vêm de vetorização automática e **não substituem o arquivo-fonte do designer**. Se existir o original vetorial (AI, CDR, PDF), ele deve prevalecer.

### 2.2 Cor

A marca tem uma única cor oficial: o amarelo-esverdeado **`#D4CD31`**, medido nos arquivos de logo. O restante da paleta é neutro, para que o amarelo seja o foco.

**Regra de proporção (proposta):** neutros escuros ou claros ocupam cerca de 90% da área. O amarelo ocupa no máximo 10% e fica reservado para o que importa: ação principal, destaque, foco e logo.

#### Tema escuro (padrão)

| Token | Hex | Uso | Contraste |
|---|---|---|---|
| `bg` | `#0B0B0C` | Fundo da página | – |
| `surface` | `#18181B` | Cards, seções | – |
| `surface-raised` | `#222226` | Menus, modais | – |
| `border-subtle` | `#2E2E34` | Divisores **decorativos** | 1,46:1. Nunca como único indicador de limite |
| `border-control` | `#6B6B64` | Borda de campos e botões secundários | 3,67:1 sobre `bg` |
| `text` | `#F5F5F0` | Texto principal | 17,99:1 sobre `bg`, 16,20:1 sobre `surface` |
| `text-secondary` | `#B8B8B0` | Texto de apoio | 9,86:1 sobre `bg`, 8,88:1 sobre `surface` |
| `text-muted` | `#8E8E86` | Legendas, metadados | 5,96:1 sobre `bg`, 5,37:1 sobre `surface` |
| `brand` | `#D4CD31` | Marca, ação principal, foco, links | 11,78:1 sobre `bg`, 10,61:1 sobre `surface` |
| `on-brand` | `#0B0B0C` | Texto sobre fundo amarelo | 11,78:1 |
| `error` | `#FF7B7B` | Erro | 7,84:1 sobre `bg`, 7,06:1 sobre `surface` |
| `success` | `#4ADE80` | Sucesso | 11,29:1 sobre `bg`, 10,17:1 sobre `surface` |
| `info` | `#6CB6FF` | Informação | 9,16:1 sobre `bg`, 8,24:1 sobre `surface` |

#### Tema claro

| Token | Hex | Uso | Contraste |
|---|---|---|---|
| `bg` | `#FFFFFF` | Fundo da página | – |
| `surface` | `#F5F5F0` | Cards, seções | – |
| `border-control` | `#767670` | Borda de campos | 4,57:1 sobre `bg` |
| `text` | `#111111` | Texto principal | 18,88:1 |
| `text-secondary` | `#4A4A44` | Texto de apoio | 8,92:1 |
| `text-muted` | `#5C5C55` | Legendas | 6,74:1 |
| `brand-text` | `#5F5B00` | Links e destaques em texto (amarelo escurecido) | 7,04:1 sobre branco, 6,44:1 sobre `surface` |
| `brand-fill` | `#D4CD31` | **Preenchimento** (botão), nunca texto | Texto preto sobre ele: 11,78:1 |
| `error` | `#B42318` | Erro | 6,57:1 |
| `success` | `#067647` | Sucesso | 5,69:1 |
| `info` | `#1D5FB4` | Informação | 6,27:1 |

**Regras de uso**
1. **DEVE** usar apenas os pares de contraste listados acima para texto. Qualquer outra combinação precisa ser medida antes (ver 6.2).
2. **NÃO DEVE** usar `#D4CD31` como texto em fundo claro. Usar `brand-text`.
3. **DEVE** acompanhar toda cor de estado (erro, sucesso, aviso) com ícone e texto. Cor sozinha não basta **[WCAG 1.4.1]**.
4. No tema claro, botões com preenchimento amarelo **DEVEM** ter borda preta de 2 px, porque o amarelo contra o branco tem só 1,67:1 e o limite do botão precisa ser perceptível.
5. O site **DEVERIA** seguir a preferência do sistema (`prefers-color-scheme`). Se não houver preferência, usa o tema escuro. A pessoa pode alternar, e a escolha fica salva.
6. **Cores de apoio para gráficos:** não definidas. Será preciso uma paleta de 5 a 6 cores distinguíveis por quem tem daltonismo, mais um padrão ou rótulo direto (6.3).

### 2.3 Tipografia

A dupla combina o caráter técnico do logo com a legibilidade para textos longos.

| Função | Família | Pesos | Por quê |
|---|---|---|---|
| Títulos, números, destaques | **Space Grotesk** | 500, 700 | Geométrica, com traços técnicos. Acompanha a rigidez do símbolo sem o peso do wordmark. |
| Texto corrido, interface | **Inter** | 400, 500, 700 | Desenhada para telas, com alta legibilidade em tamanhos pequenos e suporte completo a português e inglês. |

Ambas têm licença aberta (SIL OFL). Fallback: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Código e dados técnicos podem usar a fonte monoespaçada do sistema (`ui-monospace`), sem baixar uma terceira família.

**O wordmark do logo não é uma fonte do guia.** Ele só aparece como imagem. Nenhum texto deve ser composto imitando o wordmark.

**Itálico:** o logo é inclinado, mas a Space Grotesk não tem itálico. **NÃO DEVE** usar itálico sintético (inclinação forçada pelo navegador). O movimento visual vem de linhas diagonais e curvas de trajetória, nunca de texto inclinado artificialmente.

**Escala tipográfica** (base 16 px, razão 1,25; valores em `tokens.json`)

| Estilo | Tamanho | Peso | Entrelinha | Fonte |
|---|---|---|---|---|
| Display | 48 a 64 px (fluido) | 700 | 1,1 | Space Grotesk |
| H1 | 40 px | 700 | 1,15 | Space Grotesk |
| H2 | 32 px | 700 | 1,2 | Space Grotesk |
| H3 | 24 px | 500 | 1,3 | Space Grotesk |
| H4 | 20 px | 500 | 1,4 | Space Grotesk |
| Corpo | 16 px | 400 | 1,6 | Inter |
| Corpo grande | 18 px | 400 | 1,6 | Inter |
| Legenda | 14 px | 400 | 1,5 | Inter |

**Regras**
1. **DEVE** usar tamanho de corpo mínimo de 16 px. Nada de texto informativo abaixo de 14 px.
2. **DEVE** usar medidas em `rem`, para respeitar o ajuste de fonte do usuário. O layout deve funcionar com texto ampliado em 200% **[WCAG 1.4.4]**.
3. **DEVE** limitar a largura da linha a 60 a 75 caracteres e alinhar à esquerda. Evitar texto justificado.
4. **NÃO DEVE** escrever parágrafos inteiros em caixa alta. Caixa alta só em rótulos curtos.
5. Os títulos seguem a ordem lógica (H1, H2, H3) sem pular níveis, e há um único H1 por página **[N4, WCAG 1.3.1]**.
6. As fontes são **hospedadas no próprio site** (por exemplo, pacote Fontsource), com `font-display: swap`. Evita requisições a terceiros e carregamento lento.

### 2.4 Grid, espaçamento e responsividade

- **Unidade base:** 4 px. Escala: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- **Pontos de quebra:** 480, 768, 1024, 1280 px. Projetar primeiro para celular.
- **Contêiner:** largura máxima de 1200 px, com margens laterais de 16 px (celular), 32 px (tablet) e 48 px (desktop).
- **Grid:** 4 colunas no celular, 8 no tablet, 12 no desktop.
- **Proximidade (Gestalt):** o espaço entre grupos deve ser pelo menos o dobro do espaço dentro do grupo.
- **Reflow:** nenhum conteúdo exige rolagem horizontal até 320 px de largura **[WCAG 1.4.10]**.

### 2.5 Forma e elevação

O símbolo é composto de arestas afiadas e curvas finas. A interface acompanha isso:
- **Raio de borda:** 2 px (padrão), 4 px (cards e botões), 8 px (modais). Evitar formas totalmente arredondadas, exceto avatares.
- **Elevação:** no tema escuro, diferenciar camadas pela cor da superfície, não por sombra.
- **Linhas de trajetória** (curvas finas amarelas) podem ser um elemento gráfico de fundo, sempre decorativo (`aria-hidden`) e nunca atrás de texto sem contraste garantido.

### 2.6 Ícones
- Estilo de traço de 2 px, cantos retos, sem preenchimento, para acompanhar o logo.
- Tamanhos: 16, 20, 24 px. Área de toque de 44 px mesmo em ícones pequenos.
- Ícone que transmite significado **DEVE** ter rótulo de texto ou `aria-label`. Ícone decorativo **DEVE** ter `aria-hidden="true"`.

### 2.7 Imagem e vídeo
- **Estilo:** fotos reais da equipe, dos testes e dos componentes, com luz natural ou de bancada. Evitar banco de imagem genérico de foguete, que não é o projeto.
- **Texto alternativo:** descreve o conteúdo e o propósito, em até 125 caracteres. Imagem decorativa usa `alt=""`.
- **Texto sobre imagem:** só sobre área com sobreposição que garanta 4,5:1.
- **Vídeo:** legendas obrigatórias, sem reprodução automática com som, controles acessíveis.
- **Pessoas:** só publicar fotos com autorização. Crédito de imagem sempre que houver autoria.
- **Peso:** formato WebP ou AVIF no site, com tamanhos responsivos.

### 2.8 Movimento
- **Propósito:** o movimento indica estado e ajuda a entender mudanças. Não deve ser enfeite. A única animação "de marca" sugerida é o traçado de uma trajetória (arco) em seções de destaque.
- **Durações:** 150 ms (microinterações), 250 ms (transições), 400 ms (entradas de seção). Easing suave de saída.
- **`prefers-reduced-motion`:** **DEVE** desativar ou reduzir qualquer animação que não seja essencial.
- **Sem** parallax por padrão, sem conteúdo que pisque, sem carrossel automático.

---

## 3. Voz e conteúdo

### 3.1 Tom de voz
Inspirador sem exagero, técnico sem hermetismo. Fala em primeira pessoa do plural ("nossa jornada", "estamos construindo"), no tom dos posts atuais, e usa frases curtas.

| Em vez de | Escrever |
|---|---|
| "Tecnologia revolucionária e inédita" | "Um foguete propelido a hidrogênio, com pouso propulsivo vertical" |
| "Sistema de arrefecimento por bypass" (sem contexto) | "O sistema de bypass leva parte do combustível para resfriar o motor" |
| "Em breve, grandes novidades!" | "Próximo teste: [data]. Veja o que vamos medir." |

### 3.2 Regras de escrita
1. **Grafia do nome:** **ITERON**, em caixa alta, em todo texto. "Projeto ITERON" na primeira menção. No cabeçalho do LinkedIn aparece "Iteron Organization"; padronizar **(proposto)**.
2. **Variante da língua:** português do Brasil ("hidrogênio", não "hidrogénio"). Um dos posts usa grafia europeia e deve ser corrigido.
3. **Termos técnicos:** na primeira menção, explicar em uma frase. Exemplo: "pouso propulsivo vertical: o foguete usa o próprio motor para pousar na vertical".
4. **Siglas:** escrever por extenso na primeira vez, seguida da sigla entre parênteses.
5. **Afirmações comprovadas:** frases como "inédito no Brasil" **DEVEM** ter fonte ou ser revistas. Quem lê desconfia de superlativos sem prova **[confiança]**.
6. **Datas e números:** `12 de março de 2026` em português. Unidades do SI com espaço (`10 km`, `20 °C`).
7. **Links:** o texto do link descreve o destino ("Ver parcerias"), nunca "clique aqui".
8. **Botões:** verbos no infinitivo ou imperativo, curtos ("Agendar reunião", "Enviar mensagem").
9. **Mensagens de erro:** o que houve e como resolver. Sem culpar a pessoa. Exemplo: "Informe um e-mail válido, como nome@exemplo.com."
10. **Emojis:** no máximo 2 por post, fora do início do texto e sem substituir palavras. Leitores de tela leem o nome do emoji. Os usados hoje (🚀, 💛) são aceitos, ao final.
11. **Hashtags:** de 3 a 5, ao final, em CamelCase (`#EngenhariaAeroespacial`) para que leitores de tela leiam corretamente.
12. **Linguagem inclusiva:** preferir termos neutros ("a equipe", "as pessoas integrantes") quando não perder clareza.

### 3.3 Idiomas
- **Português é o idioma de origem.** O inglês é traduzido para soar natural, não literal. O guia em inglês complementa esta seção.
- No site, as duas versões têm a mesma estrutura de URL (`/pt/...` e `/en/...`).
- Em posts, o idioma é identificado por texto ("PT" e "EN"), não por bandeiras. Bandeiras representam países, não idiomas.

---

## 4. Componentes e padrões do site

### 4.1 Estrutura e navegação
- **Menu principal (máx. 6 itens):** O Projeto, Equipe, Parcerias, Novidades, Agenda, Contato.
- Mesma posição e ordem em todas as páginas **[N4]**.
- A página atual é indicada visualmente e por `aria-current="page"`.
- **Seletor de idioma** no cabeçalho, escrito na própria língua ("Português", "English") e com `lang` no link. Nunca redirecionar automaticamente depois da escolha. A primeira visita pode sugerir o idioma pelo navegador, sem forçar.
- Link **"Pular para o conteúdo"** como primeiro elemento focável.
- Rodapé com redes sociais, contato, política de privacidade e idioma.

### 4.2 Botões e links

| Tipo | Aparência (tema escuro) | Uso |
|---|---|---|
| Primário | Fundo `#D4CD31`, texto `#0B0B0C`, peso 700 | Uma ação principal por tela |
| Secundário | Borda `border-control`, texto `text` | Ações complementares |
| Terciário | Texto `brand`, sublinhado | Ações leves, navegação |
| Link no texto | Cor `brand` (`brand-text` no claro) **e** sublinhado | Sempre distinguível sem depender da cor |

- Altura mínima de 44 px, preenchimento horizontal de 24 px.
- Estados: padrão, hover, foco (anel de 2 px `brand`, afastado 2 px, no claro `#111111`), ativo, desabilitado, carregando. O desabilitado mantém o texto legível e explica o motivo quando possível.
- O estado de carregamento mostra texto ("Enviando…"), não só um ícone **[N1]**.

### 4.3 Formulários (contato e agendamento)
1. Um **rótulo visível** acima de cada campo. O placeholder serve de exemplo, nunca de rótulo **[N6]**.
2. Campos obrigatórios marcados com texto ("obrigatório"), não só com asterisco.
3. `type`, `inputmode` e `autocomplete` corretos (`name`, `email`, `tel`).
4. Validação ao sair do campo e ao enviar. Mensagem junto ao campo, ligada por `aria-describedby`, com ícone e texto **[N9]**.
5. Após o envio com erro, o foco vai para o resumo de erros, que lista cada problema com link para o campo.
6. Sucesso confirmado em uma região `role="status"` e **por e-mail**, com o que acontece a seguir **[N1]**.
7. Proteção contra spam sem prejudicar a acessibilidade: campo oculto (honeypot) e limite de envios. Evitar CAPTCHA de imagem.
8. Aviso curto de privacidade (LGPD) junto ao botão: quais dados, para quê e por quanto tempo.

### 4.4 Agendamento de reunião
1. Mostrar as etapas (Escolher horário, Seus dados, Confirmação) e a posição atual.
2. Informar o **fuso horário** e a duração antes da escolha.
3. Dizer de forma clara que o horário é uma **solicitação** e que o ITERON vai confirmar ou sugerir outro **[modelo conceitual, N1]**. Estado "Pendente de confirmação" depois do envio.
4. Alternativa sem o calendário: link de e-mail para quem não puder usar a ferramenta.

### 4.5 Agenda pública
- Lista cronológica dos próximos eventos, com data, hora, fuso, local (ou "online") e link. Não depender de calendário em grade, que funciona mal no celular e com leitores de tela.
- **Estado vazio:** "Nenhum evento agendado no momento. Acompanhe nossas redes." e um botão para as redes.
- Botão "Adicionar ao meu calendário".
- Datas legíveis ("sex., 12 de março, 14h às 15h30") e marcadas com `<time datetime>`.

### 4.6 Cards, tabelas e outros
- **Cards de equipe e parceiros:** foto ou logo, nome, função, links. A área clicável é o card inteiro, com um único link principal.
- **Tabelas:** só para dados tabulares, com `<th scope>`, legenda e versão empilhada no celular.
- **Linha do tempo "Jornada":** lista ordenada (`<ol>`), com data, título e descrição. A trajetória gráfica é um enfeite à parte.
- **Modais:** só quando for indispensável. Prender o foco dentro, fechar com `Esc`, devolver o foco ao acionador.

### 4.7 Estados do sistema
- **Carregando:** esqueleto de conteúdo ou indicador com texto. Sem tela em branco.
- **Erro 404:** explicar o que houve, sugerir próximos passos e oferecer a busca ou o link para o início.
- **Sem conexão:** informar e manter o conteúdo já carregado.
- **Sucesso:** confirmar a ação, não só mudar a cor.

### 4.8 Desempenho (parte da usabilidade)
- Meta: LCP abaixo de 2,5 s e CLS abaixo de 0,1 em celular com rede 4G.
- Priorizar HTML estático. JavaScript só onde há interação.

---

## 5. Redes sociais e outros canais

### 5.1 Princípios comuns
- A mesma identidade (cores, fontes, logo, tom) em todos os canais **[N4]**.
- Cada publicação tem **uma** ideia central e **uma** ação desejada (conhecer, seguir, visitar o site, participar).
- Todo material nasce acessível: contraste, texto alternativo, legenda e linguagem simples.

### 5.2 Medidas (verificar, pois as plataformas mudam)

| Peça | Dimensão | Observação |
|---|---|---|
| Instagram, feed e carrossel | 1080 × 1350 px (4:5) | Aproveita mais tela no celular |
| Instagram, stories e reels | 1080 × 1920 px (9:16) | Deixar cerca de 250 px livres no topo e na base (interface da plataforma) |
| Instagram, avatar | 320 × 320 px | Exibido em círculo, com margem de 15% |
| LinkedIn, imagem de post | 1200 × 627 px ou 1080 × 1080 px | – |
| LinkedIn, capa da página | 1128 × 191 px | Texto pequeno some em telas estreitas. Usar só logo e uma frase curta |

### 5.3 Layout de peças gráficas (base 1080 px de largura)
- **Margens:** 86 px (8%) em todos os lados.
- **Fundo:** `#0B0B0C` ou `#18181B`. O amarelo para destaque.
- **Título:** Space Grotesk 700, mínimo de 64 px, até 12 palavras.
- **Texto de apoio:** Inter 400, mínimo de 36 px, até 30 palavras por tela.
- **Logo:** canto inferior direito ou superior esquerdo, respeitando a área de respiro.
- **Carrossel:** uma ideia por slide, indicador de progresso (1/6), primeiro slide com a promessa, último com a ação. A ordem de leitura deve ser óbvia.
- **Texto sobre foto:** sobreposição escura que garanta 4,5:1.
- **Nunca** usar texto amarelo em fundo claro, nem texto em imagem como única forma de comunicar algo importante.

### 5.4 Legendas (Instagram e LinkedIn)
1. **Primeira linha:** a mensagem principal. É o que aparece antes de "ver mais" (cerca de 125 caracteres no Instagram e 140 a 210 no LinkedIn).
2. **Corpo:** parágrafos curtos, uma linha em branco entre eles.
3. **Chamada para ação:** uma só ("Conheça o projeto em [link]").
4. **Hashtags:** de 3 a 5, ao final.
5. **Texto alternativo** preenchido na própria plataforma para cada imagem.
6. **Idioma:** português como padrão. Quando houver versão em inglês, vem depois de uma linha separadora marcada "EN".
7. **Menções:** sempre que houver parceiro ou pessoa, marcar o perfil, com autorização.

### 5.5 Vídeo
- Legendas queimadas ou arquivo de legenda, com contraste adequado.
- Os primeiros 3 s deixam claro o tema. Sem informação importante só no áudio.
- Fechamento com logo e chamada para ação.

### 5.6 Apresentações, documentos e e-mails
- **Slides:** fundo escuro ou claro conforme o contexto, mínimo de 24 pt, uma ideia por slide, logo no primeiro slide e no rodapé discreto.
- **Documentos técnicos e relatórios:** fundo branco, texto preto, `brand-text` ou preto para destaques. Capa com o logo preto.
- **E-mails:** texto simples com cabeçalho de logo, largura máxima de 600 px, botão com 44 px de altura, versão em texto. Assinatura com nome, função, ITERON e link do site.
- **Impressão em uma cor:** usar o logo preto.

---

## 6. Governança, verificação e pendências

### 6.1 Responsabilidades e versão
- **Responsável pelo guia:** a definir (6.3).
- **Versão:** `MAIOR.MENOR.CORREÇÃO`. Mudança de cor ou logo é versão maior. Novo componente é menor. Ajuste de texto é correção.
- **Como propor mudança:** abrir uma issue ou pull request no repositório com o problema, a proposta e a justificativa em IHC (qual princípio apoia).
- **Registro de mudanças** no final deste documento.

### 6.2 Verificação antes de publicar

**Checklist para qualquer peça**
- [ ] Logo na versão correta, com área de respiro e sem alteração.
- [ ] Texto com contraste de pelo menos 4,5:1 (3:1 se grande), verificado em um medidor de contraste.
- [ ] Fonte da família do guia e tamanhos nos mínimos.
- [ ] Linguagem simples, termos técnicos explicados, nome grafado "ITERON".
- [ ] Texto alternativo, legenda ou transcrição presentes.
- [ ] Uma ideia e uma ação.
- [ ] Informações revisadas (datas, nomes, números, fontes).
- [ ] Autorização de imagem e de menção de pessoas e parceiros.

**Checklist adicional para páginas do site**
- [ ] Navegação completa só por teclado, com foco sempre visível.
- [ ] Ordem de títulos correta, `lang` declarado, link para pular conteúdo.
- [ ] Ampliação de 200% e largura de 320 px sem perda de conteúdo.
- [ ] `prefers-reduced-motion` e `prefers-color-scheme` respeitados.
- [ ] Teste com leitor de tela (NVDA ou VoiceOver) nos fluxos principais.
- [ ] Verificação automática (axe ou Lighthouse) sem erros graves.
- [ ] Páginas equivalentes em PT e EN, com `hreflang` configurado.
- [ ] Formulário testado com dados válidos e inválidos.

**Avaliações recomendadas (baixo custo)**
- **Avaliação heurística** com a lista de Nielsen (1.2) por 2 a 3 pessoas, a cada versão relevante.
- **Teste dos 5 segundos:** mostrar a página inicial por 5 s e perguntar "o que é este projeto e o que posso fazer aqui?".
- **Teste de usabilidade** com 5 pessoas do público (estudante, professor, patrocinador) nas tarefas "entender o projeto", "marcar uma reunião" e "encontrar o próximo evento".

### 6.3 Pendências e decisões em aberto

| # | Item | Situação |
|---|---|---|
| 1 | Confirmar públicos prioritários e personalidade da marca | A confirmar |
| 2 | Grafia oficial do nome (ITERON) e ajuste do nome no LinkedIn | Proposto |
| 3 | Aprovar os SVGs gerados e o lockup horizontal. Localizar o arquivo vetorial original, se existir | Gerado, a validar |
| 4 | Marcas soltas nos cantos do `Logo_Transparencia.png` | Verificado: não há pixels fora do símbolo. A marca vista era artefato de visualização |
| 5 | Validar área de respiro e tamanhos mínimos do logo | Proposto |
| 6 | Validar a dupla tipográfica (Space Grotesk e Inter) | Proposto |
| 7 | Paleta de apoio para gráficos | A definir |
| 8 | Conferir imagens dos posts do Instagram contra este guia | Pendente de prints |
| 9 | Fonte para a afirmação "inédito no Brasil" | A verificar |
| 10 | Responsável pelo guia e canal de decisões | A definir |
| 11 | Confirmar medidas das plataformas, que mudam com frequência | A verificar |

### 6.4 Registro de mudanças
- **0.1 (rascunho):** primeira versão baseada nas logos oficiais e nos textos do LinkedIn.
