---
name: elipse-xquery
description: >
  Elipse E3/Power XQuery — Consulta Hierárquica: gera XML da árvore.
  Função global `XQuery(obj,script,[err])` (**`Application.XQuery` NÃO
  existe**; **só SCRIPT, link recusado ≥7.0.641**) ou `AppXQuery` (via `parent.AddObject`, NÃO CreateFile;
  `DefaultObjectPath`=raiz default). @foreach percorre filhos E
  coleções (_NewEnum, ex. Links). @set reatribui var externa (@var só
  declara); @next/@break no loop. **@if com função EXIGE chaves
  `{TypeName(Me)='X'}`**. Attr?=Me opcional: omite se propriedade não
  existe. **Strings SÓ aspas duplas.** Fim de linha:
  Chr(10) ou vbCrLf, tanto faz. `[$Type]` NÃO existe (use
  `{TypeName(Me)}`); `Application` como contexto FUNCIONA no Viewer.
  Query em `[?Server]`/obj remoto roda server-side (_InternalXQuery).
  Auditar Links, License, exportar. Triggers: "XQuery", "AppXQuery",
  "@foreach", "@recurse", "@with", "@vbscript", "RunXQuery",
  "@elseif", "AddObject AppXQuery", "Attr?=Me", "@next", "@break",
  "@set", "Chr(10)", "_InternalXQuery", "DefaultObjectPath",
  "_NewEnum".
---

# Elipse E3 / Power — XQuery (Consulta Hierárquica do Aplicativo)

**XQuery** é uma linguagem declarativa de consulta que percorre a hierarquia de objetos de uma aplicação Elipse E3/Power e gera um **XML** com o resultado. É a forma "DOM-like" de inspecionar/exportar a árvore do projeto via script.

> **Companion skills:**
> - [`creating-scripts-by-scripts`](../creating-scripts-by-scripts/SKILL.md) — script onde o XQuery é chamado (eventos, AddScript)
> - [`elipse-server-runtime-info`](../elipse-server-runtime-info/SKILL.md) — usar `[?Server]` como objeto de contexto (License, Domain, etc.)
> - [`elipse-elipsex-xcontrol`](../elipse-elipsex-xcontrol/SKILL.md) — percorrer hierarquia de ElipseX

---

## 2 pontos de uso

### 1. Função global `XQuery()` (qualquer script)

Definida em `E3Globals` (via typelib). **Atenção:** é função
**global escondida** disponível em Studio, E3Run e Viewer — **NÃO chame
com `Application.XQuery`**, esse método não existe:

```vb
' ✅ CORRETO — função global:
result = XQuery(ContextObject, strQuery, outError)

' ❌ ERRADO — Application.XQuery não existe (alucinação comum):
' result = Application.XQuery(ContextObject, strQuery, outError)
```

> 🔴 **`XQuery` é só de SCRIPT — NÃO use em expressão de link/associação (a partir do 7.0.641).**
> A partir do **7.0.641** uma associação com `XQuery(...)` é **recusada** na compilação da expressão: fica com
> valor **Null e qualidade ruim**, igual a uma função inexistente, e a **Verificação de Domínio** a acusa como
> link inválido. Em script (Studio, E3Run, Viewer) continua igual. **Antes do 641** a associação era aceita e
> **executava a consulta a cada reavaliação** (`XQuery(Parent, "<D>")` → `<D />`, q=192) — operação pesada
> num link. Precisa do XML numa propriedade? Calcule em script (evento/UserEvent) e grave o resultado.

Assinatura:
- **`ContextObject`** — objeto E3 individual (UaDriver, Screen, DataServer, etc.).
  Pode ser `Nothing`. **NÃO aceita o projeto raiz** — passe um objeto específico.
- **`strQuery`** — string com o script XQuery (linhas separadas por `Chr(10)`)
- **`outError`** (Variant, opcional, byref) — recebe lista de erros
- **Retorno** — string XML, ou `""` em caso de erro (mensagens vão p/ `outError`)

```vb
Sub Btn_Click()
    Dim xml, errs, NL
    NL = Chr(10)   ' vbCrLf tambem funciona (o parser normaliza CR/CRLF)
    xml = XQuery(Application.GetObject("Dados"), _
        "<{Name}>"                       & NL & _
        " @foreach"                      & NL & _
        "  <{TypeName(Me)} Name>"        & NL & _
        "   @recurse", errs)
    MsgBox xml
End Sub
```

### 2. Objeto `AppXQuery` (Studio + script)

Inserido no projeto como **"Consulta Hierarquia do Aplicativo (xml)"** (ClassName interno: `AppXQuery`). Tem editor visual no Studio com botões Verificar/Executar e painel de resultado. Criado na **v6.6** (2023-08).

> ⚠️ **CreateFile NÃO funciona — use AddObject (confirmado via teste 2026-06-08):**
>
> **AppXQuery é objeto-FILHO** (não arquivo de projeto). Pode ser inserido em **3 containers válidos:**
> - **Viewer** (ex.: `Viewer1`)
> - **Screen** (qualquer Tela)
> - **DataServer / DataFolder** (`Dados`, `Dados.Pasta1`, etc.)
>
> **❌ `Application.CreateFile` SEMPRE falha** (7 variantes de ClassName testadas):
> - `AppXQuery` e `Standard.AppXQuery` → erro `0x80070057` ("classe não é válida para os métodos CreateFile ou ListFiles" — reconhecida mas rejeitada por NÃO ser file-level)
> - `Panel.AppXQuery`, `DB.AppXQuery`, `DataAccess.AppXQuery`, `Consulta Hierarquia do Aplicativo (xml)`, `Application.AppXQuery` → `0x80004005` (não existe)
>
> **✅ Criação via script — use `parent.AddObject("AppXQuery", True, "Nome")`** — *empiricamente confirmado em Screen no teste 2026-06-08 15:23:*
> ```vb
> Set tela = Application.GetObject("TelaProbe")
> Set xq   = tela.AddObject("AppXQuery", True, "ProbeXQueryObj")    ' ✅ funciona
> xq.Script = "<{Name}>" & Chr(10) & " @foreach" & Chr(10) & "  <{TypeName(Me)} Name>"
> ```
>
> **✅ Criação via GUI:** botão direito no Viewer/Tela/DataServer (no Organizador) → Inserir → Standard → Consulta Hierarquia do Aplicativo (xml) → renomear.
>
> Depois: `Application.GetObject("ProbeXQueryObj")` retorna a instância (nome curto funciona se único), `.Script = ...`, `.RunXQuery(...)`, `.VerifyXQuery(...)` rodam normais.

| Membro | Tipo | Descrição |
|--------|------|-----------|
| `Script` | string R/W (multilinha) | Código fonte da consulta XQuery |
| `DefaultObjectPath` | string R/W | Caminho (relativo ao AppXQuery) do objeto raiz padrão. Vazio = o próprio AppXQuery |
| `VerifyXQuery([outErrors])` | método → Bool | Valida sintaxe. Se falhar, preenche `outErrors` (se passado) |
| `RunXQuery([RootObjectOrPath], [outErrors])` | método → string | Executa a consulta e retorna XML |

```vb
' Executando o AppXQuery via script:
Dim xq, xml, errs
Set xq = Application.GetObject("AppXQueryInventario")
xml = xq.RunXQuery(, errs)            ' usa DefaultObjectPath
' OU passando objeto/caminho:
xml = xq.RunXQuery(Application.GetObject("[?Server].License"), errs)
xml = xq.RunXQuery("Dados.Motor1", errs)
```

**`RunXQuery` — comportamento de `RootObjectOrPath`:**
- Pode ser **objeto** (`Application.GetObject(...)`, local ou remoto)
- Pode ser **string com path** — avaliada relativa ao AppXQuery; se não achar, tenta como path remoto
- Se omitido, usa o valor de `DefaultObjectPath`
- Em sucesso retorna XML string; em falha retorna `""` e preenche `outErrors`. **Se `outErrors` for omitido, dispara erro de script** — passe um Variant byref para evitar isso.

> ⚠️ **AppXQuery é NÃO-VISUAL — não use props/métodos visuais (corrigido na 7.0).** Até a 7.0 ele **exibia** props visuais sem sentido — `Angle`, `X`, `Y`, `Width`, `Height`, `Visible`, `Enabled`, `Layer`, `TabStop`, `HasFocus`, `MouseOver`, `MouseOverChild` + método `SetFocus` — na Lista de Propriedades / aba Associações / AppBrowser, **mesmo num contexto de servidor**. Agora ficam **ocultas** (igualando E3Query/LinePrinter/AlarmFilter, que já as escondiam; o fix ainda ocultou `FitObject` e `TransformMatrix` nos 4). **Não dependa dessas props** — o AppXQuery expõe só o que importa: `Script`, `RunXQuery`/`VerifyXQuery`, `DefaultObjectPath`, etc.

---

## Regras fundamentais (LEIA ANTES DE ESCREVER)

### 1. Separador de linha: `Chr(10)`, `Chr(13)` ou `vbCrLf` — todos valem
O parser do XQuery converte `\r` e `\r\n` em `\n`: CR, LF e CRLF são o **mesmo** fim de linha, em
qualquer versão desde que o XQuery existe (E3 5.5). A documentação que diz que CRLF quebra o parser com
`@recurse outside @foreach` está errada; um teste no Power v7 também rodou com `vbCrLf` (inclusive
`@recurse`). Os exemplos desta skill usam `Chr(10)` só por convenção:

```vb
Dim NL : NL = Chr(10)   ' convenção; vbCrLf ou Chr(13) dão o mesmo resultado
xqScript = "linha1" & NL & "linha2" & NL & "linha3"
```

> **Se vir erro `@recurse outside @foreach`:** o `@recurse` não está indentado **dentro** de um
> `@foreach`. Confira a indentação, não o separador de linha.

### 2. Indentação define aninhamento XML

A estrutura XML de saída é controlada por **espaços no início de cada
linha do script**. Não existe delimitador de bloco (`{}`, `</>`); o nível
hierárquico vem do número de espaços à esquerda.

| Espaços | Nível na saída XML |
|---------|-------------------|
| 0       | Elemento raiz     |
| 1       | Filho do raiz     |
| 2       | Neto do raiz      |
| 3       | Bisneto do raiz   |

**Exemplo com 3 níveis (UaDriver → UaSubscription → UaTag):**
```
<{Name} EndPointURL EndPointURL2>                     ← 0sp: raiz (UaDriver)
 @foreach                                              ← 1sp: itera filhos
  <{TypeName(Me)} S ?= Scan>                          ← 2sp: UaSubscription
  @foreach                                             ← 2sp: itera filhos da Sub
   <{TypeName(Me)} ItemID AdviseType S ?= Scan>       ← 3sp: UaTag
```

### 3. O objeto raiz já nasce como `Me`

Desde **v6.6 build 187**, o objeto-contexto **já está em
`Me` desde a 1ª linha** — não é mais necessário um `@foreach` inicial
para "carregar" a raiz. O primeiro `@foreach` varre **os filhos da raiz**
(não a raiz em si). E o elemento raiz **pode ter atributos/propriedades
na mesma linha**: `<{Name} EndPointURL EndPointURL2>`.

> O erro `Multiple xml root elements (trying to add 'X', already has 'Y')`
> NÃO é causado pelos atributos do raiz — é causado por **falta de
> indentação** no `@foreach`/elementos filhos.

---

## Linguagem XQuery — comandos

Todos os comandos começam com `@`. Estrutura por indentação (similar a Python/YAML).

| Comando | Sintaxe | Efeito |
|---------|---------|--------|
| `@foreach` | `@foreach` | Itera **filhos** do objeto corrente. Itens podem ser `IEcoTreeItem` ou **coleções** (`_NewEnum`/`IEnumVariant` — desde v6.6 build 179) |
| `@recurse` | `@recurse` | **Re-executa o `@foreach` pai** para enumerar os filhos do objeto atual (recursão na árvore). Para profundidade conhecida, `@foreach` aninhados com indentação são mais previsíveis. ⚠️ Fora de um `@foreach` (indentação errada) dá `@recurse outside @foreach` |
| `@with` | `@with Expr` ou `@with Expr?` | Troca o "Me" corrente para `Expr` (que deve retornar um **objeto**) para os comandos filhos. `?` no final torna a expr **opcional** (silencia erro se falhar) |
| `@var` | `@var Nome` ou `@var Nome = expr` | Declara variável local (valor `Empty` se sem `=`). **Escopo é o bloco atual** — deixa de existir ao sair de `@if`, etc. |
| `@set` | `@set var = { expr }` | Altera valor de variável **já declarada**, mesmo em escopo superior. (v6.6) |
| `@if` | `@if Expr` ou `@if { Expr }` | Bloco condicional. **Use chaves `{}`** quando a expressão contém chamada de função (`TypeName(Me)`) ou operadores compostos — sem chaves, o parser dá `Invalid character '('` (confirmado empiricamente 2026-06-03 Studio v7+). Identificadores simples (`@if Me.Quality = 0`) funcionam sem chaves. **Padrão seguro: sempre `@if { ... }`** |
| `@elseif` | `@elseif Expr` ou `@elseif { Expr }` | Encadeado a `@if`; testa `Expr` se o anterior foi falso. |
| `@else` | `@else` | Encadeado a `@if`/`@elseif`; executa se todos foram falsos. |
| `@next` | `@next` | Pula para o próximo item do `@foreach` corrente (como `continue`). (v6.6) |
| `@break` | `@break` | Interrompe o `@foreach` corrente (como `break`). (v6.6) |
| `@vbscript` | `@vbscript { ... }` | Bloco de código VBScript com `Function`/`Sub` reutilizáveis. **Deve ser o PRIMEIRO comando do script; só um @vbscript por consulta.** (v6.6) |

---

## Sintaxe de elementos XML

Dentro de comandos, qualquer linha com `<TagName ...>` emite um elemento XML. Pode ser vazio (`<Tag />` implícito) ou abrir/fechar conforme aninhamento com `@foreach`/`@recurse`.

### Formas de atributo

```
<Tag Attr1 Attr2=Expr Attr3={expressao_vbscript} Attr4="literal" Attr5?=Expr Attr6=Me>
```

| Forma | Significado |
|-------|-------------|
| `Attr` (só o nome) | Equivalente a `Attr=Me.Attr` — puxa a propriedade do objeto corrente. Ex: `<Link Source>` puxa `Me.Source` |
| `Attr=Expr` | Expressão (suporta identificadores compostos: `Me.Parent.Name` — v6.6) |
| `Attr={expr}` | Expressão entre chaves — útil para chamadas como `{TypeName(Me)}` |
| `Attr="texto literal"` | String literal (**só aspas duplas**, simples não são aceitas) |
| `Attr?=Expr` | **Opcional**: se a expr falhar (ex: propriedade não existe), silencia o erro e **omite o atributo** do XML |
| `Attr=Me` | **Coerção**: pega o `Value` do objeto. Se objeto não tiver Value, dá erro (use `Attr?=Me` para silenciar) |

### Nome da tag também aceita expressão

```
<{TypeName(Me)} Name DocString>
  @recurse
```
Gera `<DemoTag Name='X' DocString='...' />`, `<InternalTag Name='...' .../>`, etc.

A documentação oficial menciona um
identificador especial **`[$Type]`** equivalente a `TypeName(Me)`:
```
<{[$Type]} Name PathName>
```
> ❌ **NÃO existe:** `[$Type]` dá `variable/property '$Type' not found
> in expression '[$Type]'` (testado no Power v7). Os únicos identificadores
> especiais do XQuery são `Me` e `Application`; qualquer outro nome é buscado
> como variável local (`@var`) e depois como propriedade de `Me`.
>
> **Use `{TypeName(Me)}`:**
> ```
> <{TypeName(Me)} Name>   ' ✅ funciona em qualquer build
> ```

---

## Expressões — formas aceitas

Em `@var`, `@if`, `@set`, valores de atributo e dentro de `{ }`:

| Forma | Exemplo | Notas |
|-------|---------|-------|
| **Constante numérica** | `@var i = 10`<br>`@var pi = 3.141592` | Com ou sem ponto |
| **Constante string** | `@var s = "Abcd1234"` | ⚠️ **Só aspas duplas** desde v6.6 b187. Aspas simples NÃO são aceitas |
| **Identificador** | `Name`, `Value`, `MeuVar` | Variável local (`@var`) ou propriedade de `Me` |
| **Identificador com `[]`** | `@var x = [Exceção]` | Para nomes complexos / palavras reservadas / com espaços |
| **Identificador composto** | `Me.Parent.Name`<br>`Me.Application.PathName` | OK desde v6.6. Funciona inclusive **fora** das `{}`: `Name={Me.Name}` ≡ `Name=Me.Name` ≡ `Name` |
| ~~Identificador especial~~ | ~~`[$Type]`~~ | ❌ **Não existe** — citado na documentação, mas dá `variable/property '$Type' not found`. Use `{TypeName(Me)}` |
| **Pré/pós inc/dec** | `counter++`, `++counter`,<br>`counter--`, `--counter` | ⚠️ **Apenas em variáveis locais** (`@var`). Em propriedade de objeto dá erro |
| **Expressão VBScript** | `{ Left(Name, 5) }`<br>`{ Value > 500 OR AlarmActive }`<br>`{ Parent.Name = "Folder" }` | Pode chamar `Function`s do `@vbscript` e acessar `Application` via `objeto.Application` |

---

## `@vbscript` — funções reutilizáveis

Permite declarar `Function`/`Sub` VBScript que ficam disponíveis nas expressões da consulta.

**Regras (v6.6):**
1. `@vbscript` deve ser o **primeiro comando** do script
2. **Apenas um** `@vbscript` por consulta
3. As `Function`s podem ser chamadas em expressões `{ ... }` do XQuery
4. Para acessar o objeto corrente dentro da função, **passe `Me` como parâmetro**
5. Para acessar `Application`, use a propriedade `.Application` que todo objeto E3 expõe

```
@vbscript
{
Function Details(o)
  Details = "(" & TypeName(o) & ")" & o.Name
End Function

Function FirstChildName(o)
  If o.Count > 0 Then
    FirstChildName = o.Item(1).Name
  Else
    FirstChildName = ""
  End If
End Function

Sub TraceMe(o)
  o.Application.Trace o.PathName & ";" & TypeName(o)
End Sub
}

@foreach
  <{TypeName(Me)} TypeAndName={Details(Me)} First?={FirstChildName(Me)}>
    @recurse
```

> 💡 **Use @vbscript para o que as expressões não fazem direto:** chamar métodos de objeto (`Me.Item(1).Name`), `If/Else`, formatação condicional, logging via `Application.Trace`, etc.

---

## Particularidades da linguagem

- **Strings**: somente aspas duplas `"..."` (simples já não são aceitas no XQuery; dentro do `@vbscript` segue regra do VBScript)
- **Comentários**: padrão VBScript com `'` (REM só dentro do `@vbscript`)
- **Continuação de linha**: `_` no fim da linha (próxima linha com indentação livre). **Vale também para LISTAS DE ATRIBUTOS dentro de uma tag XML** — se quiser quebrar `<Tag Attr1 Attr2 Attr3>` em várias linhas, cada linha intermediária precisa terminar com `_`. Sem o `_`, o parser dá `Expected attribute name` na quebra. Confirmado empiricamente 2026-06-03 no Studio v7+. Padrão seguro: ou tudo em UMA linha, ou cada linha intermediária com `_` no final.
- **Identificadores compostos**: OK desde v6.6 — `Me.Name`, `Me.Parent.Value`, `Me.Application.PathName`
- **Objeto raiz já nasce como `Me`** (desde v6.6) — não é mais necessário `@foreach` inicial para "carregar" a raiz; o primeiro `@foreach` já varre os filhos

### ❌ NÃO existe / não funciona
| ❌ | ✅ Use no lugar |
|---|-----------------|
| `Application.XQuery(...)` (NÃO existe — alucinação comum) | Função global `XQuery(obj, script, errs)` |
| `Me.Item(1).Name` direto numa expressão | Crie `Function` em `@vbscript` e chame: `{First(Me)}` |
| Aspas simples em literais (`Attr='x'`) | Aspas duplas: `Attr="x"` |
| `@vbscript` no meio do script | `@vbscript` deve ser o primeiro comando |
| `[$Type]` (identificador especial citado na documentação) | `{TypeName(Me)}` |
| `counter++` em propriedade de objeto | Inc/dec só em variáveis locais (`@var`) |
| ~~Passar projeto raiz~~ — **CORREÇÃO 2026-06-08:** passar `Application` direto FUNCIONA no Viewer (retorna varredura a partir do Viewer node — `<Viewer1><FrameSet Name='_top'/></Viewer1>`). A doc oficial diz "não aceita projeto raiz", mas empiricamente `Application` (no contexto Viewer) é aceito | — |

---

## Contextos de execução

| Onde rodar | Como |
|------------|------|
| **Studio** (design-time) | Editor do AppXQuery — botão Executar/Verificar |
| **Viewer / Servidor / script** | função **global `XQuery(obj, script, [errs])`** (SEM `Application.` — esse não existe) ou `AppXQueryInstance.RunXQuery(...)` |
| **Servidor a partir do Viewer** (v6.6) | Quando o XQuery roda sobre um objeto do servidor ou Domínio Remoto, internamente chama `_InternalXQuery` (função "escondida" em todos os objetos E3) — **a consulta executa no servidor e só o XML resultante volta ao Viewer**. Transparente ao desenvolvedor. |
| **Servidor, caminho com alias LOCAL de Domínio Remoto** | `RunXQuery` do AppXQuery **no servidor** com caminho `Alias:...` cujo alias aponta para o próprio Domínio (pelo `DefaultObjectPath` ou pelo argumento). **A partir do 7.0.679** devolve o XML: o alias é retirado e o caminho resolve **a partir da raiz** (`L:Pasta1` sem o DataServer dá *Cannot find object*); alias em qualquer caixa. **Do 7.0.127 ao 7.0.678** devolve vazio e o erro `Cannot find object from link '<caminho>'`; contorno nesses builds: função `XQuery` sobre `Application.GetObject` do caminho com alias (objetos de dados), ou o caminho **sem** o alias para `[?Server]`. No Viewer e em Domínio Remoto de verdade sempre funcionou. À parte: `Application.GetObject("Alias:[?Server]...")` **no servidor** dá `8004F6BA`. |

```vb
' Ex: Viewer consultando licenças do servidor — roda no server, só XML retorna:
' (função GLOBAL XQuery — NÃO Application.XQuery; separador de linha = Chr(10))
Dim xml
xml = XQuery(Application.GetObject("[?Server].License"), _
  "<{Name}>" & Chr(10) & _
  "  @foreach" & Chr(10) & _
  "    <{Name} Limit? Used? IsUnlimited?>", Empty)
```

---

## Exemplos prontos

### 1. Inventário simples de uma pasta de dados
```
<{Name}>
  @foreach
    <{TypeName(Me)} Name>
      @recurse
```
Saída:
```xml
<Dados>
  <DemoTag Name='DataHora' />
  <InternalTag Name='EnableAlarmingMode' />
  <DataFolder Name='Motor1'>
    <InternalTag Name='Status' />
  </DataFolder>
</Dados>
```

### 2. Auditoria de **Links/Associações** de uma Tela
```
<root>
  @foreach
    @var Object = {Me.PathName}
    @with Me.Links?
      @foreach
        <Link Object Property Source>
    @recurse
```
Saída:
```xml
<root>
  <Link Object='TelaX.Grupo1.TextBox5' Property='Value' Source='TelaX.xq.DefaultObjectPath' />
  <Link Object='TelaX.Grupo1.txResult' Property='Value' Source='Dados.x.ResultXML + Dados.x.ResultErrors' />
</root>
```

### 3. Contadores de licença do `[?Server]` (servidor remoto OK)
```
<{Name}>
  @foreach
    <{Name} Limit? Used? IsUnlimited?>
```
Contexto: `[?Server].License`. Saída:
```xml
<License>
  <IoDrivers Limit='-1' Used='0' IsUnlimited='True' />
  <ViewersControl Limit='-1' Used='1' IsUnlimited='True' />
  <Studios Limit='1' Used='1' IsUnlimited='False' />
  <StorageTags Limit='-1' Used='0' IsUnlimited='True' />
</License>
```

### 4. Função reutilizável via `@vbscript`
```
@vbscript
{
Function FirstChild(o)
  If o.Count > 0 Then
    FirstChild = o.Item(1).Name
  Else
    FirstChild = ""
  End If
End Function
}

<Root Type={TypeName(Me)} Name>
  @foreach
    <{TypeName(Me)} Name PN={Parent.Name} First?={FirstChild(Me)}>
      @recurse
```

### 5. Filtrar com `@if` + `@next`
```
@foreach
  @if Me.Quality = 0
    <BadQuality Name PathName={Me.PathName} />
    @next
  ' (aqui só passam os de qualidade Good)
  <Good Name>
```

### 6. Contador global com `@var` + inc/dec + `{TypeName(Me)}`
> ⚠️ Use `{TypeName(Me)}` — **`[$Type]`/`$Type` NÃO funciona no Power v7** (refutado empírico 2026-06-08, `variable/property $Type not found`; ver acima).
```
<root>
 @var $counter = 1
 @foreach
  <{TypeName(Me)} N=Name P=PathName T={TypeName(Me)} W="0" R={$counter++}>
   @recurse
```

### 7. Template completo — varredura de UaDrivers + Subscriptions + Tags

Padrão prático para inventariar drivers e exportar XML em arquivo:

```vb
Dim DRV_PREFIX, DRV_COUNT, i, sN, drvObj
Dim xqScript, xmlResult, pErrors
Dim fso, fLog, fPath, NL
Dim found, notFound

DRV_PREFIX = "UA_Drv"
DRV_COUNT  = 100
found      = 0
notFound   = 0

fPath = "C:\Temp\Scan_UaDrivers.xml"
Set fso = CreateObject("Scripting.FileSystemObject")
If Not fso.FolderExists("C:\Temp") Then fso.CreateFolder "C:\Temp"
Set fLog = fso.CreateTextFile(fPath, True)
fLog.WriteLine "<?xml version=""1.0"" encoding=""utf-8""?>"
fLog.WriteLine "<Scan>"

NL = Chr(10)   ' (vbCrLf tambem funciona)

' Estrutura: UaDriver > UaSubscription > UaTag
xqScript = "<{Name} EndPointURL EndPointURL2>"             & NL & _
           " @foreach"                                      & NL & _
           "  <{TypeName(Me)} S ?= Scan>"                   & NL & _
           "  @foreach"                                     & NL & _
           "   <{TypeName(Me)} ItemID AdviseType S ?= Scan>"

For i = 1 To DRV_COUNT
    sN = Right("0000" & CStr(i), 4)
    Err.Clear
    Set drvObj = Application.GetObject(DRV_PREFIX & sN)   ' SEM prefixo de projeto

    If drvObj Is Nothing Or Err.Number <> 0 Then
        notFound = notFound + 1
        fLog.WriteLine "  <!-- " & DRV_PREFIX & sN & " nao encontrado -->"
        Err.Clear
    Else
        Err.Clear
        xmlResult = XQuery(drvObj, xqScript, pErrors)   ' ✅ função global
        If Err.Number <> 0 Then
            fLog.WriteLine "  <!-- ERRO " & DRV_PREFIX & sN & ": " & Err.Description & " -->"
            notFound = notFound + 1
            Err.Clear
        Else
            fLog.WriteLine "  " & xmlResult
            found = found + 1
        End If
        If pErrors <> "" Then
            Application.Trace "  [AVISO] " & DRV_PREFIX & sN & ": " & pErrors
        End If
    End If
Next

fLog.WriteLine "</Scan>"
fLog.Close
```

**XML resultante (exemplo):**
```xml
<Scan>
  <UA_Drv0001 EndPointURL="opc.tcp://host1:48012" EndPointURL2="opc.tcp://host2:48012">
    <UaSubscription S="1000"/>
    <UaTag ItemID="ns=2;s=Dados.TagUA0001" AdviseType="0" S="1000"/>
  </UA_Drv0001>
  ...
</Scan>
```

> 💡 **GetObject para drivers IODrv: SEM prefixo de projeto.**
> ✅ `Application.GetObject("UA_Drv0001")`
> ❌ `Application.GetObject("E3App.UA_Drv0001")` (falha)

---

## Tabela de erros — mensagem → causa → fix

Mensagens marcadas com 🧪 foram **textualmente capturadas via teste 2026-06-08 (Power v7)** — copiadas dos `outErrors` reais.

| Mensagem de erro | Causa | Fix |
|------------------|-------|-----|
| `Object doesn't support this property or method` (`0x1B6`) 🧪 | Chamou `Application.XQuery(...)` — método não existe | Usar `XQuery()` função global, sem `Application.` |
| `@recurse outside @foreach` | `@recurse` fora de um `@foreach` — indentação errada (não é o separador: CR, LF e CRLF são equivalentes) | Indentar o `@recurse` abaixo do `@foreach` que ele deve repetir |
| `Multiple xml root elements (trying to add 'X', already has 'Y')` | `@foreach` sem indentação — elementos filhos ficam no nível raiz | Adicionar espaços antes do `@foreach` e dos elementos filhos |
| `Invalid character '('` + `Expected end of line` 🧪 | `@if` com chamada de função sem chaves (ex: `@if TypeName(Me) = "X"`) | Use `@if { TypeName(Me) = "X" }` |
| `Expected attribute name` | Quebra de linha entre atributos sem `_` | Cada linha intermediária deve terminar com `_` (continuação VBScript) |
| `@vbscript is only allowed on the first level` 🧪 | `@vbscript` aninhado dentro de `@foreach`/`@if` | Mover o `@vbscript` para o nível raiz do script |
| `@vbscript must be the first statement in the query script` 🧪 | Múltiplos blocos `@vbscript` | Consolidar tudo em UM único `@vbscript` no início |
| `Failed to get object value in attribute 'X' (with object 'Y')` 🧪 | `Attr=Me` (ou `Attr=Expr.Value`) num objeto que não tem `Value` (DataFolder, Screen, etc.) | Adicionar `?`: `Attr?=Me` silencia e omite o atributo |
| `variable/property '$Type' not found in expression '[$Type]'` 🧪 | `[$Type]` não existe no XQuery (só `Me` e `Application` são identificadores especiais) | Use `{TypeName(Me)}` em vez de `[$Type]` |
| `Xml element name cannot be empty` 🧪 | Tag dinâmica como `<{Expr}>` onde a expressão retornou string vazia (ex: `<{[$Type]}>` quando `[$Type]` falha) | Verificar a expressão da tag |
| `XQuery` retorna `""` sem erro visível | Consulta falhou silenciosa, ou contexto inválido | Ler `varErrors` byref |
| Erro em string com aspas simples | Build 187+ só aceita aspas duplas | Trocar `'...'` por `"..."` |
| `Cannot find object from link ':[?Server]'` | `[?Server]` em design-time | Em design-time use o nó `Servidor` direto; em runtime `[?Server]` funciona |

---

## Histórico de versões — features × build (referência)

| Recurso | Versão / Build |
|---------|----------------|
| Função global `XQuery()`; comandos `@foreach`, `@recurse`, `@var`, `@if/@elseif/@else`, `@vbscript`; atributos `attr`/`attr?`/`= expr`; inc/dec (o `[$Type]` documentado nunca existiu — use `{TypeName(Me)}`) | E3/Power **5.5.145** |
| Identificadores compostos (`Me.Parent.Name`) | v6.6 **build 156** |
| Comandos `@next`, `@break`, `@set` | v6.6 **build 156** |
| `@vbscript` plenamente funcional; acesso a `Application` | v6.6 **build 156** |
| `_InternalXQuery` (Viewer → Servidor / Domínio Remoto) | v6.6 **build 175** |
| Comando `@with` (+ `?`); `@foreach` em coleções (`_NewEnum`) | v6.6 **build 179** |
| Objeto **AppXQuery**; strings só aspas duplas; comentário `'`; continuação `_`; raiz já é `Me` | v6.6 **build 187** |
| Race condition `[?Server]` 1ª chamada após restart | **7.0.127** (fix) |

---

## Notes & gotchas

### Bugs históricos (referência)

| Versão fix | Problema |
|-----------|----------|
| E3 7.0.127 (2025) | XQuery em `[?Server]` falhava na **primeira chamada** após reinício do servidor (race condition: a resolução do link era assíncrona e o link não estava pronto). Fix: pegar objeto direto, como `Application.GetObject`. **Testar nos 3 contextos** (Studio/Viewer/servidor) com links raiz, Domínios Remotos e alias local. |
| E3 7.0.126 (2025) | XML gerado mudou indevidamente (efeito colateral de mudanças do E3Web). Corrigido para manter comportamento histórico no XQuery. |
| v6.6 | `@recurse` aninhado dava `@foreach with invalid object` ao terminar de iterar — objeto de contexto ficava zerado. Corrigido. |

### Armadilhas práticas

- **AppBrowser usa prefixo `:`** para paths absolutos (ex: `:Servidor`, `:Viewer`, `:Tela1`). Esse `:` faz parte do path quando você seleciona pelo AppBrowser do AppXQuery — **NÃO é erro**, é a convenção do Elipse para caminhos a partir da raiz da aplicação.
- **`[?Server]` só resolve em RUNTIME** (Viewer/Servidor rodando) — em design-time no Studio, escrever `[?Server]` (com ou sem `:`) gera `Cannot find object from link`. Para testar em design-time, use o nó **`Servidor`** (root do servidor de dados, visível no AppBrowser) — equivale a varrer tudo do servidor sem depender de runtime. Em runtime, `[?Server]` aciona o `_InternalXQuery` interno e a consulta roda no servidor.
- **Estrutura típica no AppBrowser** do AppXQuery: `:Tela1` (a Tela onde está o AppXQuery), `:Viewer` (com _top/AppGeneral/Telas), `:Servidor` (com `?Server`, DataServers, pastas, drivers — UaDriver/IODriver/OPCDriver ficam direto sob aqui ou em pastas). **Para varrer drivers, escolha `:Servidor`**.

- **Escopo de `@var`**: variáveis declaradas dentro de `@if` deixam de existir ao sair do bloco. Use `@set` para alterar variável de escopo superior.
- **`@with` opcional (`?`)**: imprescindível ao acessar coleções que podem estar vazias (ex: `@with Me.Points?` em DrawLine sem pontos).
- **Atributo com `?`** (`Attr?=Expr`): use sempre que a propriedade pode não existir naquele tipo de objeto. Sem `?`, o XQuery aborta com erro.
- **`Attr` (sozinho) puxa de `Me`**: cuidado com colisões — `<Link Source>` resolve para `Me.Source` (correto em Link). Em objeto sem `Source`, omita ou use `Source=...` com expr explícita.
- **Métodos de objeto não funcionam em expressões inline**: `Me.Item(1).Name` falha. Wrappear em `@vbscript Function`.
- **Server-side é transparente**: quando o objeto-contexto é do servidor/remoto, a consulta migra automaticamente. Não tente "forçar" via mecanismo manual.
- **Modo de retorno do `RunXQuery`**: se `outErrors` for omitido e a consulta falhar, **dispara erro de script** — sempre passe um Variant byref se quiser tratar a falha:
  ```vb
  Dim errs : errs = Empty
  xml = xq.RunXQuery(, errs)
  If Len(xml) = 0 Then MsgBox "XQuery falhou: " & errs
  ```

---

## Casos de uso típicos

- **Auditoria**: listar todos os Links (associações) de uma Tela, com Object/Property/Source
- **Inventário**: enumerar tags de um DataServer, screens de uma aplicação, etc.
- **Diagnóstico de licença**: contadores do `[?Server].License` (Used/Limit/IsUnlimited de cada categoria)
- **Exportação**: gerar XML da estrutura do projeto para integração externa
- **Documentação**: gerar relatório da árvore com tipos e propriedades-chave
- **Validação**: filtrar objetos com Quality≠Good, sem DocString, sem associação esperada, etc.
