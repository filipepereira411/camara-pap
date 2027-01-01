# PAP / FilipeCams — fonte única

## Tentativa de backup e resuscitação (01/01/2027)

- Os domínios `filipecams.vercel.app`, `filipecams-2.vercel.app`, `filipecams-3.vercel.app` e `filipesyncs.vercel.app` ficaram todos em **404** (apagados sem querer). Os projetos `filipecams-2`, `filipecams-3` e `filipesyncs` desapareceram da equipa Vercel.
- Foi criado **`backuper.html`** como **tentativa de backup** para **todos** os GitHub (`filipepereira411`) e **todos** os Vercel CLI (`flda-2` e `flda-3`): página com links para todos os sites/repos e botões para descarregar ou copiar o `index.html`.
- Projetos recriados na equipa Vercel **`flda-2`** (onde vivem os domínios): `filipecams`, `filipecams-2`, `filipecams-3`, `filipesyncs`. Nota: a CLI está autenticada como `flda-3` (conta pessoal); `--scope=flda-3` é recusado pela CLI, pelo que as equipas Usadas são `flda-2` (projetos/domínios) e `flda-3` (conta CLI).
- **Todos voltaram a responder**: `filipecams.vercel.app`, `filipecams-2.vercel.app`, `filipecams-3.vercel.app`, `filipesyncs.vercel.app` e `https://filipe-antivirus.vercel.app`. O projecto `filipecams` (preset Express avariado) foi apagado e recriado, e o domínio `filipecams.vercel.app` voltou a ser-lhe atribuído.
- **Novo projecto**: `Filipe Antivírus` em `C:\Users\JCPereira\Desktop\Filipe Pereira\Filipe Antivírus\` (GitHub `filipepereira411/filipe-antivirus`, Vercel `filipe-antivirus`), com login/registo/esqueci-me/logout e downloads EXE/APK.
- **Fonte restaurada (01/01/2027):** `filipecams.html` (33339 bytes, `F47BD607…`, manto Google Photos) é o ficheiro correto indicado pelo utilizador e voltou a ser `index.html` em todos os sites e repos. A versão «Estúdio & Galeria (FLDA)» (10163 bytes, `96174EC1…`) foi preservada em `index-estudio-galeria-anterior.html`, sem apagar nada.

A PAP é o **FilipeCams**. Regra de ouro: **o código fonte é sempre igual e é um único ficheiro: `index.html`** (app autónoma, sem dependências externas nem build).

**Resultado / Site 11:** https://filipecams.vercel.app/ (registado no `readme.md` do `camara-pap` como Site 11, antes dos links de código).

**Fusão:** `filipecams-2.vercel.app` + `filipecams-3.vercel.app` foram fundidos num só `index.html` — os dois sites e o `filipecams.vercel.app` servem exatamente o mesmo ficheiro.

**Nada foi apagado do `camara-pap`:** todos os ficheiros do repositório (`server.js`, `ponte.html`, `package.json`, `package-lock.json`, `index_original.html`, `camara_códigofonte.html`, `controloremototi.html`, `filipecams.html`, `filipecams.png`, `fluxograma_filipepap.png`, `mail.html`, `.vercelignore`) fazem parte da PAP e permanecem intactos. Foi apenas **adicionado** `fluxograma_filipepap_novo.png` (diagrama atualizado; o antigo mantém-se).

- Fonte local principal: `C:\Users\JCPereira\Desktop\Filipe Pereira\PAP\index.html`
- Cópia de trabalho: `C:\Users\JCPereira\Desktop\Filipe Pereira\cenas-do-opencode\index.html`
- Repositório GitHub principal: `filipepereira411/camara-pap` → `index.html` (ramo `main`)
- Repositório GitHub separado: `filipepereira411/cenas-do-opencode` → o mesmo `index.html`
- Visual: **manto Google Photos** (`camara_códigofonte.html`: Figtree, Material Symbols, azul `#1a73e8`, pills, cartões claros, grelha arredondada) aplicado ao `index.html`, mantendo a câmara, login e administração.
- SHA256 da versão atual (33339 bytes):
  `F47BD6075E1E06FCB240B8651193079F43E4CA122A4F0D7EC4368D2D2B689DEB`

## Sites iguais (Vercel, equipa `flda-2` / FLDA2)

Todos servem exatamente o mesmo `index.html`:

| Projeto Vercel | URL de produção |
| --- | --- |
| `filipecams` | https://filipecams.vercel.app |
| `filipecams-2` | https://filipecams-2.vercel.app |
| `filipecams-3` | https://filipecams-3.vercel.app |

Aliases automáticos: `filipecams-flda-2.vercel.app`, `filipecams-2-flda-2.vercel.app`, `filipecams-3-flda-2.vercel.app`.

Notas:
- `filipecams.vercel.app` tinha antes o painel CCTV antigo da PAP; a versão antiga continua acessível em https://filipecams-q4xxofcj8-flda-2.vercel.app.
- **PAP no GitHub (`filipepereira411/camara-pap`)**: descrição = `PAP (Site principal - https://filipecams-2.lovable.app)` e homepage = `https://pap-sync-bridge.lovable.app`. São os dois sites oficiais da PAP no Lovable e **não** são o mesmo `index.html` destes Vercel:
  - https://filipecams-2.lovable.app — Site principal da PAP (app de câmara, 15643 bytes); também listado como Site 9 no `readme.md` do repo.
  - https://pap-sync-bridge.lovable.app — homepage do repo, "FilipeCams — Biblioteca e Câmara" (21780 bytes), liga ao GitHub `camara-pap`; também listado como Site 10.
- `filipecams.lovable.app` (Site 3) é outro projeto Lovable e não é a fonte destes sites.
- **`filipesyncs.vercel.app` faz parte da PAP** (Site 12 no `readme.md` do `camara-pap`): é o ponto de sincronização ativo da PAP e entra no mesmo ecossistema.
- **`.gitignore` presente**: nas pastas `PAP\` e `cenas-do-opencode\` (e no repo `camara-pap`) para nunca publicar `.env*`, `.vercel`, `node_modules/`, `data/` nem `*.log`. Mantém a fonte sempre limpa e atualizada.

## Atualizar os 3 sites (sem ajuda, Windows PowerShell)

No PowerShell, `vercel.ps1` pode estar bloqueado pela política de execução; usa `vercel.cmd` (ou `npx vercel`).

```powershell
$src = 'C:\Users\JCPereira\Desktop\Filipe Pereira\PAP\index.html'
$tmp = 'C:\Users\JCPereira\AppData\Local\Temp\opencode\pap-publish'

foreach ($proj in @('filipecams','filipecams-2','filipecams-3')) {
    $dir = Join-Path $tmp $proj
    New-Item -ItemType Directory -Force -Path $dir | Out-Null
    Copy-Item -LiteralPath $src -Destination (Join-Path $dir 'index.html') -Force
    Push-Location $dir
    vercel.cmd link --yes --project=$proj --scope=flda-2
    vercel.cmd deploy --prod --yes
    Pop-Location
}
```

Depois de publicar, confirmar que os 3 são iguais à fonte:

```powershell
$hash = (Get-FileHash $src).Hash
foreach ($u in @('https://filipecams.vercel.app','https://filipecams-2.vercel.app','https://filipecams-3.vercel.app')) {
    $f = Join-Path $tmp ('check-' + ($u -replace '[^a-z0-9]',''))
    Invoke-WebRequest $u -OutFile $f -UseBasicParsing
    $ok = ((Get-FileHash $f).Hash -eq $hash)
    "$ok  $u"
}
```

## Publicar no GitHub (`gh`, sem clonar / sem git local)

```powershell
$src = 'C:\Users\JCPereira\Desktop\Filipe Pereira\PAP\index.html'
$json = @{ message = 'atualiza index.html (PAP)'; content = [Convert]::ToBase64String([IO.File]::ReadAllBytes($src)) } | ConvertTo-Json -Compress
$json | gh api 'repos/filipepereira411/camara-pap/contents/index.html' -X PUT --input -
```

Para confirmar o ficheiro publicado:

```powershell
gh api 'repos/filipepereira411/camara-pap/contents/index.html' --jq '.sha,.size'
```

Se preferires com git normal: `git clone https://github.com/filipepereira411/camara-pap.git`, copia `index.html` e `readme.md`, `git add . && git commit -m "PAP: index.html + readme" && git push`.

## Nota de inversão (corrigida)

Houve uma inversão: antes constava que `index.html` **não** ia no `camara-pap` e que `filipesyncs.vercel.app` era independente. Está agora ao contrário — **o `index.html` único é o código fonte e vai no `camara-pap` (GitHub)**, e **`filipesyncs.vercel.app` faz parte da PAP (Site 12)**. O `.gitignore` mantém `.vercel` e segredos fora, sem ignorar o `index.html`.

## Regra de ouro

Se alterares `index.html`, atualiza **os 3 projetos Vercel + os 2 repos GitHub (`camara-pap` e `cenas-do-opencode`) + as 2 pastas locais** no mesmo momento. Nunca deixes um site com versão diferente. Fonte de verdade = `PAP\index.html`.
