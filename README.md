# sighweb — components/ (Code Connect ready)

Estrutura de código dos componentes React do design system **SIGH-WEB**, já
preparada para conexão com o Figma via **Code Connect**.

## Estrutura

Uma pasta por componente:

```
components/
  QButton/
    QButton.tsx         <- implementação real do componente (stub gerado, você preenche)
    QButton.figma.tsx    <- arquivo de Code Connect (liga ao node do Figma)
    index.ts             <- barrel export
  QInput/
    ...
  ...
```

16 componentes foram escaneados no arquivo Figma **SIGH-WEB - DS**
(`fileKey: EXtprJ9elOOW24MPmQSnBU`) via `get_context_for_code_connect`, e cada
`.figma.tsx` usa `figma.enum` / `figma.boolean` / `figma.string` mapeando as
**Component Properties reais** de cada node (não um mapeamento genérico):

| Componente | Props mapeadas | Pendências |
|---|---|---|
| QButton | style, size, state, color (Primary/Negative), rounded, elevated, label, startIcon, endIcon | — |
| QIconButton | style, size, state, color, round, elevated | — |
| QButtonGroup | style, size, color, rounded, thirdButton, fourthButton, fifthButton | — |
| QBtnDropdown | split, style, size, opened, state, color, rounded, elevated, label, icon | `slot` (INSTANCE_SWAP) |
| QInput | style, state, disable, dense, labelPosition, startSection, placeholder, endSection, label, value, hint, required, control, clearable | `clearableIcon`, `dropdown` (INSTANCE_SWAP) |
| QSelect | opened, state | poucas Component Properties definidas hoje no Figma |
| QChip | rtl, style, size, state, dense, rounded, label, removable | `removeIcon` (INSTANCE_SWAP) |
| QBadge | style, transparent, rounded, color, label, labelVisible, icon | — |
| QToolbar | type, title | `slot` (INSTANCE_SWAP, usado quando Type=Swap) |
| QTabs | selected, state, orientation, dense, label, icon, labelVisible, notification | — |
| QBreadcrumbs | linked, gutter, label, labelVisible, icon, separatorVisible | `separatorIcon` (INSTANCE_SWAP) |
| QPagination | gutter, type, withBoundary, current, pages, startEnd | — |
| QTooltip | rtl, arrowPosition, arrow, label | — |
| QItem | state, flip, textLayout, label, caption, overline, startSection, endSection, separatorVisible | `dropdown` (INSTANCE_SWAP) |
| QUploader | uploaded, title, titleVisible, progressVisible, progressLabel, loadedValueLabel, loadedValueVisible | — |
| QMenu | **nenhuma** | node sem Component Properties — `.figma.tsx` deixado vazio de propósito, veja comentário no arquivo |
| RadioIndicator | checked, state, size, dense | — |
| QRadio | state, flip, dense, label, description, descriptionText | `checked` NÃO é Component Property — controle via lógica de RadioGroup no código, não via prop |
| CheckboxIndicator | checked, state, indeterminate, size, dense | — |
| QCheckbox | state, flip, dense, label, description, descriptionText | `checked`/`indeterminate` NÃO são Component Property do wrapper — mesmo caso do QRadio |
| TableItem | labelText, label, icon, state, type, textStyle, separator, dense, alignment | `slot` (INSTANCE_SWAP, quando Type=Swap) |
| QDialog | footer, header, title | `slot` (INSTANCE_SWAP — conteúdo do corpo) |
| QDate | headline, headlineYear, header, type, orientation | células internas (Month/Year/Calendar cell) não expostas como props do QDate |
| QBanner | buttons, text, icon, rounded, dense, alignment | — |
| QAvatar | label, size, type, rounded | — |
| QSeparator | orientation, padding, dense | — |
| ExpansionItem | text, opened, layout | conteúdo do QItem interno e do slot não expostos como props deste wrapper |
| NotificationBar | badge, badgeText, avatar, notificationText, secondaryButton, primaryButton, icon, simpleText, notification, status | — |
| BadgeIndicator | status (Red/Yellow/Green) | — |

**Nota técnica (corrigida em 04/09/2026):** quando uma opção de variante do Figma tem espaço ou caractere especial no nome (ex.: `"Single line"`, `"← Left"`, `"snackbar vertical"`), a chave dentro de `figma.enum(...)` **precisa estar entre aspas** — `{ 'Single line': 'singleLine' }`, não `{ Single line: 'singleLine' }` (isso é JavaScript inválido). Essa varredura foi rodada em todos os 29 componentes deste pacote e nenhuma chave sem aspas ficou pendente.

**Sobre QRadio e QCheckbox:** dentro do Figma, o node "Radio Indicator"/"Checkbox Indicator" aninhado dentro do `QRadio`/`QCheckbox` está congelado em `Checked=Off` — ou seja, o estado marcado/desmarcado não é uma variante do componente-wrapper, e sim algo que só existe no componente-filho (`RadioIndicator`/`CheckboxIndicator`), que é o node certo pra ver todos os estados de "checked". No seu código, isso normalmente vira um estado controlado (`checked`, `onChange`) do próprio `<QRadio>`/`<QCheckbox>`, então ao implementar o componente real vocês vão querer adicionar essa prop de volta — só não tem como o Code Connect mapear automaticamente porque o Figma não expõe essa variação nesse node específico.

**Sobre as pendências "INSTANCE_SWAP":** são propriedades do tipo "trocar
instância" (ex.: um ícone ou slot que pode ser substituído por outro
componente). Mapear isso corretamente exige `figma.instance(...)` apontando
para os componentes de código equivalentes a cada opção — não dava pra
inferir esse mapeamento com segurança sem saber quais componentes de ícone
específicos vocês usam no código, então ficaram como TODO comentado em cada
arquivo.

> Existem outros nodes na página "🔣┆Componentes" do Figma (ex.: `@Section`,
> `@Slot`, sub-componentes internos) que não viraram pasta própria aqui por
> serem partes internas/privadas de outros componentes. Podemos gerar mais
> conforme for necessário.

## Passo a passo para colocar isso no repo

1. Copie a pasta `components/` para dentro do seu repositório `sighweb`
   (ex.: `src/components/`).
2. Instale a dependência de Code Connect:
   ```bash
   npm install --save-dev @figma/code-connect
   ```
3. Ajuste `figma.config.json` (incluso neste pacote) se o caminho dos
   componentes no seu repo for diferente de `src/components`.
4. Implemente de verdade cada `<Nome>.tsx` (hoje são stubs) com o
   markup/estilo real do design system.
5. Em cada `<Nome>.figma.tsx`, confira:
   - se o **node-id** aponta para o componente certo (já vem preenchido, mas
     vale conferir se o Figma não sofreu alguma reorganização);
   - se os nomes passados em `figma.string('...')` / `figma.boolean('...')`
     batem com as **Component Properties** reais definidas no Figma (hoje
     estão como TODO — os componentes no arquivo ainda não têm properties
     nomeadas, então isso vai precisar ser alinhado com quem mantém o Figma).
6. Autentique o CLI do Code Connect (uma vez):
   ```bash
   npx figma connect --token <seu-token-de-acesso-pessoal-do-figma>
   ```
7. Publique as conexões:
   ```bash
   npx figma connect publish
   ```
   Isso lê todos os `*.figma.tsx` do repo e envia o mapeamento para o Figma.
   A partir daí, ao selecionar o componente no Figma, o painel "Code" mostra
   o snippet React real.

## E a conversa com o Claude?

Depois que os arquivos estiverem publicados no GitHub (`sighweb`), me avise o
caminho final de cada componente no repo (ex.:
`src/components/QButton/QButton.tsx`). Com isso eu uso as ferramentas do
Figma (`add_code_connect_map` / `send_code_connect_mappings`) para revisar ou
recriar os vínculos diretamente pela API, sem precisar que você rode o CLI
manualmente — ambos os caminhos (CLI local ou API via Claude) escrevem o
mesmo tipo de mapeamento no Figma.

Não existe hoje um conector de GitHub disponível nesta conversa, então o
commit/push para o `sighweb` precisa ser feito por você (terminal, Claude
Code, ou GitHub Desktop) — mas todo o conteúdo já vem pronto aqui.
