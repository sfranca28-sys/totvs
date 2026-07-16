# Documentação — Classe `HtmltoPdf`

Geração de relatórios em **HTML** com conversão automática para **PDF** via navegador em modo *headless* (Microsoft Edge / Google Chrome / Chromium).

| | |
|---|---|
| **Versão** | 12.2310 |
| **Autor** | Silvano Franca |
| **Desde** | 12/04/2026 |
| **Interface** | Fluente (todos os métodos de configuração/construção retornam `Self`) |

---

## 1. Visão geral

`HtmltoPdf` é uma classe utilitária e reutilizável. Em vez de montar o HTML "na mão", o desenvolvedor:

1. **Instancia** a classe com `New()`.
2. **Configura** a identidade visual (cores, título, logo, página, fonte…).
3. **Constrói** o conteúdo com métodos auxiliares (`AddSecao`, `AddTabela`, `AddBlocoInfo`, `AddDestaque`, `AddParagrafo`, `AddQRCode`…).
4. **Gera** o PDF chamando `ToPdf()`.

O fluxo interno é: monta uma string HTML completa (com CSS embutido, cabeçalho e rodapé fixos), grava um `.html` temporário, invoca o navegador em modo *headless* com o parâmetro `--print-to-pdf` e produz o PDF final.

### Como funciona internamente

```
New()  →  Set*/Add*  →  ToPdf()
                          │
                          ├─ Build()        monta o HTML completo (head + CSS + body)
                          ├─ MemoWrite()    grava o .html temporário
                          ├─ ShellExecute() chama o navegador headless --print-to-pdf
                          └─ (opcional) abre o PDF / apaga o .html temporário
```

### Requisitos

- **Navegador headless** instalado (Edge, Chrome ou Chromium). A classe tenta localizá-lo automaticamente; se não encontrar, use `SetBrowser()`.
- Geração de PDF projetada principalmente para **Windows** (o `ToPdf` usa caminhos e `ShellExecute` no padrão Windows). A detecção de navegador cobre Windows, Linux e macOS.
- O **QR Code** depende de uma biblioteca JavaScript via CDN (necessita acesso à internet na máquina que gera o PDF).
- A pasta `c:\temp\` é usada como destino padrão dos arquivos temporários.

---

## 2. Ciclo de uso resumido

```advpl
Local oPdf := HtmltoPdf():New()      // 1. Instancia      (OBRIGATÓRIO)

oPdf:SetTitulo("Meu Relatório")      // 2. Configura      (OPCIONAL)
oPdf:AddSecao("Dados")               // 3. Constrói       (OPCIONAL, mas é o conteúdo)

If !oPdf:ToPdf("c:\temp\rel.pdf")    // 4. Gera o PDF     (OBRIGATÓRIO)
    ConOut(oPdf:GetErro())           //    Trata o erro   (RECOMENDADO)
EndIf
```

---

## 3. Métodos — obrigatórios x opcionais

> A classe possui **um único método obrigatório de fato** (`New`) e **um método obrigatório para produzir resultado** (`ToPdf`). Todo o restante é opcional e possui valores padrão.

### Resumo

| Método | Categoria | Obrigatório? | Padrão / Observação |
|---|---|---|---|
| `New()` | Construtor | ✅ **Sim** | Cria o objeto e aplica todos os defaults |
| `ToPdf(cArqPdf, cArqHtml)` | Saída | ✅ **Sim** | Sem ele nenhum PDF é gerado |
| `SetTitulo(cTitulo)` | Configuração | ⬜ Opcional* | Vazio. *Recomendado preencher |
| `SetCores(cColor1, cColor2)` | Configuração | ⬜ Opcional | `#2e5e8c` / `#3a6ea5` |
| `SetLogo(cLogo)` | Configuração | ⬜ Opcional | Vazio → exibe texto "LOGO" |
| `SetEmpresa(cEmpresa)` | Configuração | ⬜ Opcional | `SM0->M0_NOME` (se SX0/SM0 aberto) |
| `SetPrograma(cPrograma)` | Configuração | ⬜ Opcional | `Funname()` |
| `SetPagina(cTam, cOrient)` | Configuração | ⬜ Opcional | `A4` / `portrait` |
| `SetFonte(cFonte, nTam)` | Configuração | ⬜ Opcional | Arial / `8.5`pt |
| `SetBrowser(cPath)` | Configuração | ⬜ Opcional** | Autodetectado. **Obrigatório se não localizar |
| `SetCabecalho(lLigado)` | Configuração | ⬜ Opcional | `.T.` (ligado) |
| `SetRodape(lLigado)` | Configuração | ⬜ Opcional | `.T.` (ligado) |
| `SetManterHtml(lManter)` | Configuração | ⬜ Opcional | `.F.` (apaga o .html temporário) |
| `SetAbrirPdf(lAbrir)` | Configuração | ⬜ Opcional | `.T.` (abre o PDF ao final) |
| `AddCss(cCss)` | Configuração | ⬜ Opcional | Injeta CSS adicional |
| `SetBody(cBody)` | Conteúdo | ⬜ Opcional | Substitui todo o corpo |
| `AddHtml(cHtml)` | Conteúdo | ⬜ Opcional | Anexa HTML cru |
| `AddSecao(cTitulo, nNivel)` | Conteúdo | ⬜ Opcional | `nNivel` 1 (h1) ou 2 (h2) |
| `AddParagrafo(cTexto)` | Conteúdo | ⬜ Opcional | — |
| `AddBlocoInfo(aLinhas)` | Conteúdo | ⬜ Opcional | Bloco "rótulo: valor" |
| `AddTabela(aColunas, aLinhas, aAlinha)` | Conteúdo | ⬜ Opcional | Tabela de dados |
| `AddDestaque(cRotulo, cTexto)` | Conteúdo | ⬜ Opcional | Caixa de destaque |
| `AddQuebraPagina()` | Conteúdo | ⬜ Opcional | Força nova página |
| `AddQRCode(cTexto, nTam)` | Conteúdo | ⬜ Opcional | `nTam` padrão `120` |
| `LimparBody()` | Conteúdo | ⬜ Opcional | Zera o corpo acumulado |
| `Build()` | Saída | ⬜ Opcional | Retorna o HTML (chamado internamente pelo `ToPdf`) |
| `GetErro()` | Diagnóstico | ⬜ Recomendado | Retorna a última mensagem de erro |
| `IsOk()` | Diagnóstico | ⬜ Opcional | `.T.`/`.F.` do último processamento |
| `_Css()` `_Cabecalho()` `_Rodape()` `_DetectarBrowser()` `_Escape()` `_ArqTemp()` | Internos (`Protected`) | 🚫 Não chamar | Uso interno da classe |

---

## 4. Referência detalhada de cada método

### 4.1. Construtor

#### `New()` — ✅ OBRIGATÓRIO
Cria a instância e aplica todos os valores padrão (cores, fonte, página A4 retrato, cabeçalho/rodapé ligados, navegador autodetectado etc.). Também tenta preencher a empresa do rodapé com `SM0->M0_NOME` caso a tabela esteja aberta.

```advpl
Local oPdf := HtmltoPdf():New()
```

---

### 4.2. Métodos de configuração (todos opcionais e encadeáveis)

#### `SetTitulo( cTitulo )`
Define o título exibido no centro do cabeçalho e na tag `<title>`. Recomendado preencher.

```advpl
oPdf:SetTitulo("Ordem de Produção 11367201002")
```

#### `SetCores( cColor1, cColor2 )`
Cor **primária** (cabeçalho, títulos de seção, linhas, bordas) e **secundária** (cabeçalho das tabelas). Aceita qualquer cor CSS (`#hex`, nome etc.). Parâmetros vazios são ignorados (mantém o padrão).

```advpl
oPdf:SetCores("#18786F", "#2AA63E")   // verde corporativo
```

#### `SetLogo( cLogo )`
Nome do arquivo de imagem do logo. O arquivo é buscado no diretório web do RPO (`GetRmtInfo()[13]`). Se vazio ou inexistente, é exibido o texto "LOGO".

```advpl
oPdf:SetLogo("emplas.png")
```

#### `SetEmpresa( cEmpresa )`
Texto exibido no rodapé. Por padrão usa a razão social (`SM0->M0_NOME`).

```advpl
oPdf:SetEmpresa("EMPLAS INDÚSTRIA E COMÉRCIO LTDA")
```

#### `SetPrograma( cPrograma )`
Identificação do programa exibida no cabeçalho. Padrão: `Funname()`.

```advpl
oPdf:SetPrograma("HTML0001")
```

#### `SetPagina( cTamanho, cOrientacao )`
Tamanho (`"A4"`, `"Letter"`…) e orientação (`"portrait"` / `"landscape"`).

```advpl
oPdf:SetPagina("A4", "landscape")
```

#### `SetFonte( cFonte, nTamanho )`
Família de fonte CSS e tamanho base em pontos.

```advpl
oPdf:SetFonte('Calibri, Arial, sans-serif', 9)
```

#### `SetBrowser( cPath )`
Caminho do executável do navegador headless. Use **apenas** quando a detecção automática falhar (ou para forçar um navegador específico).

```advpl
oPdf:SetBrowser("C:\Program Files\Google\Chrome\Application\chrome.exe")
```

#### `SetCabecalho( lLigado )` / `SetRodape( lLigado )`
Liga/desliga o cabeçalho ou o rodapé fixos (que se repetem em todas as páginas). Padrão `.T.`.

```advpl
oPdf:SetCabecalho(.T.)
oPdf:SetRodape(.F.)   // sem rodapé
```

#### `SetManterHtml( lManter )`
Se `.T.`, **não** apaga o `.html` temporário após gerar o PDF (útil para depurar o layout). Padrão `.F.`.

```advpl
oPdf:SetManterHtml(.T.)
```

#### `SetAbrirPdf( lAbrir )`
Se `.T.` (padrão), abre o PDF automaticamente após gerá-lo. Em rotinas *batch*/servidor, defina `.F.`.

```advpl
oPdf:SetAbrirPdf(.F.)
```

#### `AddCss( cCss )`
Injeta regras CSS adicionais, acrescentadas ao final do `<style>`. Permite sobrescrever/estender o visual padrão.

```advpl
oPdf:AddCss(" .destaque { background:#fffae6; } h1.secao { text-transform:uppercase; } ")
```

---

### 4.3. Métodos de construção de conteúdo (opcionais e encadeáveis)

#### `AddSecao( cTitulo, nNivel )`
Título de seção. `nNivel` = `1` → `<h1>` (maior); `2` → `<h2>` (menor). Padrão `1`.

```advpl
oPdf:AddSecao("Empenho", 1)
oPdf:AddSecao("Recurso", 2)
```

#### `AddParagrafo( cTexto )`
Parágrafo de texto comum (com escape de HTML automático).

```advpl
oPdf:AddParagrafo("Relatório gerado automaticamente pelo sistema.")
```

#### `AddBlocoInfo( aLinhas )`
Monta um bloco no formato **"rótulo: valor"** em grade. Recebe um **array de linhas**; cada linha é um **array de pares** `{cRotulo, cValor}`. Um par sozinho ocupa a linha inteira; vários pares ficam lado a lado. **Máximo recomendado de 3 pares por linha.**

```advpl
Local aInfo := {}
aAdd( aInfo, { {"Produto", "T35NT000006"}, {"Descrição", "TAMPA 35 MM PP NATURAL"} } )
aAdd( aInfo, { {"Emissão", "24/06/2026"}, {"Quantidade", "20.000"}, {"Unidade", "UN"} } )
aAdd( aInfo, { {"Centro de Custo", "11140001001"}, {"Situação", "Normal"} } )
oPdf:AddBlocoInfo( aInfo )
```

#### `AddTabela( aColunas, aLinhas, aAlinha )`
Tabela de dados padrão com cabeçalho colorido e zebra automática.
- `aColunas` — array com os títulos das colunas.
- `aLinhas` — array de linhas; cada linha é um array de células.
- `aAlinha` *(opcional)* — alinhamento por coluna: `"esq"`, `"cen"` ou `"dir"`. Sem informar, o padrão é à esquerda.

```advpl
Local aCols   := { "Código", "Descrição", "Quantidade", "UM" }
Local aRows   := {}
Local aAlinha := { "esq", "esq", "dir", "cen" }
aAdd( aRows, { "ESCRIT00035", "ETIQUETA PRODUCAO RL C/663", "18,000", "MT" } )
aAdd( aRows, { "FITAAD00001", "FITA ADESIVA RL 72X100MTS", "18,000", "KG" } )
oPdf:AddTabela( aCols, aRows, aAlinha )
```

#### `AddDestaque( cRotulo, cTexto )`
Caixa de destaque (com borda e fundo) para observações. O `cRotulo` é opcional e aparece em negrito.

```advpl
oPdf:AddDestaque("Observação:", "PV 021341 - OHANA ***")
oPdf:AddDestaque("", "Texto sem rótulo em destaque.")
```

#### `AddQuebraPagina()`
Força o início de uma nova página a partir desse ponto.

```advpl
oPdf:AddQuebraPagina()
```

#### `AddQRCode( cTexto, nTam )`
Gera um QR Code exibido no cabeçalho, a partir do conteúdo `cTexto`. `nTam` é o tamanho em pixels (padrão `120`). **Requer acesso à internet** (biblioteca via CDN).

```advpl
oPdf:AddQRCode("11367201002", 60)
```

#### `AddHtml( cHtml )`
Anexa HTML cru diretamente ao corpo (avançado; sem escape).

```advpl
oPdf:AddHtml(" <div style='text-align:center'><b>Assinatura</b></div> ")
```

#### `SetBody( cBody )`
Substitui **todo** o corpo acumulado por um HTML informado (avançado).

```advpl
oPdf:SetBody(" <p>Corpo definido manualmente</p> ")
```

#### `LimparBody()`
Zera todo o conteúdo já acumulado no corpo (útil para reaproveitar a mesma instância em outro relatório).

```advpl
oPdf:LimparBody()
```

---

### 4.4. Métodos de saída

#### `ToPdf( cArqPdf, cArqHtml )` — ✅ OBRIGATÓRIO
Gera o PDF. Retorna `.T.` em sucesso e `.F.` em falha.
- `cArqPdf` *(opcional)* — caminho do PDF de saída. Padrão: arquivo temporário em `c:\temp\`.
- `cArqHtml` *(opcional)* — caminho do `.html` intermediário. Padrão: arquivo temporário.

Em caso de falha, a mensagem fica disponível em `GetErro()`.

```advpl
If !oPdf:ToPdf("c:\temp\0001.pdf")
    ConOut(oPdf:GetErro())
EndIf
```

#### `Build()`
Retorna a string HTML completa que seria convertida (head, CSS, cabeçalho, rodapé e corpo). É chamado internamente por `ToPdf`; use somente para inspeção/depuração.

```advpl
Local cHtml := oPdf:Build()
MemoWrite("c:\temp\debug.html", cHtml)
```

---

### 4.5. Métodos de diagnóstico

#### `GetErro()` — recomendado
Retorna a última mensagem de erro (string vazia se não houver).

```advpl
ConOut(oPdf:GetErro())
```

#### `IsOk()`
Retorna `.T.` se o último processamento foi bem-sucedido, `.F.` caso contrário.

```advpl
If !oPdf:IsOk()
    MsgStop(oPdf:GetErro())
EndIf
```

---

### 4.6. Métodos internos (`Protected`) — 🚫 não chamar diretamente

Estes métodos são de uso interno da classe e não devem ser invocados pelo desenvolvedor:

| Método | Função |
|---|---|
| `_Css()` | Monta o bloco CSS completo do relatório |
| `_Cabecalho()` | Monta o HTML do cabeçalho fixo (logo, título, QR, meta) |
| `_Rodape()` | Monta o HTML do rodapé fixo |
| `_DetectarBrowser()` | Localiza o executável do navegador headless conforme o SO |
| `_Escape( cTexto )` | Faz o escape de caracteres HTML (`&`, `<`, `>`) |
| `_ArqTemp( cExt )` | Gera nome de arquivo temporário em `c:\temp\` |

---

## 5. Exemplo completo (todas as funcionalidades)

O exemplo a seguir exercita **todos** os recursos da classe. As chamadas **opcionais** estão sinalizadas com o comentário `// [OPCIONAL]`; as **obrigatórias**, com `// [OBRIGATÓRIO]`.

```advpl
#Include "TOTVS.ch"
#Include "Tlpp-core.th"

/*/{Protheus.doc} htmlFull
Exemplo COMPLETO de uso da classe HtmltoPdf, exercitando todas as
funcionalidades. As chamadas opcionais estão comentadas como [OPCIONAL].
@type Function
/*/
User Function htmlFull()

    Local oPdf         as Object
    Local cArqPdf      := "c:\temp\exemplo_completo.pdf" as character
    Local aInfo        := {} as array
    Local aCols        := {} as array
    Local aRows        := {} as array
    Local aAlinha      := {} as array

    // Abre o ambiente apenas se ainda não estiver aberto
    If Select("SX2") == 0
        RpcSetType(3)
        RpcSetEnv("01", "01")
    EndIf

    // ===== 1. INSTANCIAÇÃO =====
    oPdf := HtmltoPdf():New()                                    // [OBRIGATÓRIO]

    // ===== 2. CONFIGURAÇÃO (toda opcional — possui defaults) =====
    oPdf:SetTitulo("Ordem de Produção 11367201002")             // [OPCIONAL] recomendado
    oPdf:SetCores("#18786F", "#2AA63E")                         // [OPCIONAL] cores primária/secundária
    oPdf:SetLogo("emplas.png")                                  // [OPCIONAL] logo do cabeçalho
    oPdf:SetEmpresa("EMPLAS IND. E COM. LTDA")                  // [OPCIONAL] texto do rodapé
    oPdf:SetPrograma("HTMLFULL")                                // [OPCIONAL] id do programa
    oPdf:SetPagina("A4", "portrait")                            // [OPCIONAL] A4 retrato
    oPdf:SetFonte('Arial, "DejaVu Sans", sans-serif', 8.5)     // [OPCIONAL] fonte/tamanho
    oPdf:SetCabecalho(.T.)                                      // [OPCIONAL] cabeçalho ligado
    oPdf:SetRodape(.T.)                                         // [OPCIONAL] rodapé ligado
    oPdf:SetManterHtml(.F.)                                     // [OPCIONAL] apaga o .html temporário
    oPdf:SetAbrirPdf(.T.)                                       // [OPCIONAL] abre o PDF ao final
    // oPdf:SetBrowser("C:\...\chrome.exe")                     // [OPCIONAL] só se a detecção falhar
    oPdf:AddCss(" .destaque { background:#fffae6; } ")          // [OPCIONAL] CSS adicional

    // ===== 3. CONSTRUÇÃO DO CONTEÚDO (toda opcional) =====

    // Bloco de identificação (rótulo: valor — máx. 3 pares por linha)
    aAdd( aInfo, { {"Produto", "T35NT000006"}, {"Descrição", "TAMPA 35 MM EM PP NATURAL"} } )
    aAdd( aInfo, { {"Emissão", "24/06/2026"}, {"Quantidade", "20.000"}, {"Unidade", "UN"} } )
    aAdd( aInfo, { {"Centro de Custo", "11140001001"}, {"Situação", "Normal"} } )
    oPdf:AddBlocoInfo( aInfo )                                  // [OPCIONAL]

    // QR Code no cabeçalho (requer internet)
    oPdf:AddQRCode("11367201002", 60)                          // [OPCIONAL]

    // Caixa de destaque / observação
    oPdf:AddDestaque("Observação:", "PV 021341 - OHANA ***")   // [OPCIONAL]

    // Parágrafo livre
    oPdf:AddParagrafo("Documento gerado automaticamente.")     // [OPCIONAL]

    // Seção nível 1 + tabela de empenho
    oPdf:AddSecao("Empenho", 1)                                // [OPCIONAL]
    aCols   := { "Código", "Descrição", "Quantidade", "UM", "ARM", "Tipo" }
    aRows   := {}
    aAdd( aRows, {"ESCRIT00035", "ETIQUETA PRODUCAO RL C/663", "18,000", "MT", "20", "EMBALAGEM"} )
    aAdd( aRows, {"FITAAD00001", "FITA ADESIVA RL 72X100MTS",  "18,000", "KG", "01", "ACABADO"}   )
    aAlinha := { "esq", "esq", "dir", "cen", "cen", "esq" }     // alinhamento por coluna [OPCIONAL]
    oPdf:AddTabela( aCols, aRows, aAlinha )                     // [OPCIONAL]

    // Quebra de página
    oPdf:AddQuebraPagina()                                      // [OPCIONAL]

    // Seção nível 2 + tabela de recurso
    oPdf:AddSecao("Recurso", 2)                                // [OPCIONAL]
    aCols := { "Recurso", "Descrição", "Ferramenta", "Operação" }
    aRows := {}
    aAdd( aRows, {"SP007M", "SOPRO-BATTENFELD", "TP027", "SOPRO"} )
    oPdf:AddTabela( aCols, aRows )                              // [OPCIONAL] sem alinhamento

    // HTML cru (avançado)
    oPdf:AddHtml(" <div style='text-align:center;margin-top:8mm'>___________________________<br>Responsável</div> ") // [OPCIONAL]

    // ===== 4. GERAÇÃO =====
    If !oPdf:ToPdf(cArqPdf)                                     // [OBRIGATÓRIO]
        ConOut("[htmlFull] Erro ao gerar PDF: " + oPdf:GetErro())   // [RECOMENDADO]
        MsgStop(oPdf:GetErro(), "Falha na geração do relatório")
    EndIf

Return
```

---

## 6. Boas práticas e observações

- **Encadeamento (fluent):** como todos os métodos `Set*`/`Add*` retornam `Self`, é possível encadear: `oPdf:SetTitulo("X"):SetCores("#000","#333"):AddSecao("Y")`.
- **Reaproveitar a instância:** após um `ToPdf`, use `LimparBody()` para zerar o conteúdo e montar outro relatório com a mesma configuração visual.
- **Depuração de layout:** ative `SetManterHtml(.T.)` (ou use `Build()` + `MemoWrite`) para inspecionar o HTML gerado.
- **Execução em servidor/batch:** defina `SetAbrirPdf(.F.)` para não tentar abrir o PDF na máquina.
- **Tratamento de erro:** sempre verifique o retorno de `ToPdf()` e exiba `GetErro()`.
- **QR Code e logo:** o QR Code depende de internet (CDN) e o logo é buscado no diretório web do RPO; valide a disponibilidade desses recursos no ambiente de produção.
