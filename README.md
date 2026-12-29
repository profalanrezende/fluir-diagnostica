<div align="center">

# 🌊 Fluir Diagnóstica

### Escrita e fluência leitora, do lançamento em sala à gestão da escola!

*Cada aluno visto mês a mês. Cada turma acompanhada. Cada decisão baseada em dados.*

<br>

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.3-0e9f8a?style=for-the-badge)
![PWA](https://img.shields.io/badge/PWA-instal%C3%A1vel-1c3d6e?style=for-the-badge)
![Offline](https://img.shields.io/badge/funciona-offline-16a34a?style=for-the-badge)
![LGPD](https://img.shields.io/badge/LGPD-dados%20m%C3%ADnimos-2563eb?style=for-the-badge)

![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-backend-4285F4?style=flat-square&logo=google&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-banco%20de%20dados-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-arquivo%20%C3%BAnico-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-sem%20depend%C3%AAncias-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

---

## ✨ O que é

O **Fluir Diagnóstica** é o aplicativo de gestão pedagógica do **Ecossistema Fluir**. Ele reúne, num só lugar, o **nível de escrita** que o professor avalia todo mês e a **fluência leitora** medida pelo app **Fluir Leitura** (o jogo *Bomba de Palavras*).

O professor lança. A coordenação acompanha e devolve. A direção enxerga a escola inteira. Tudo sincronizado na nuvem, sem planilhas soltas, sem papel perdido e sem retrabalho.

> 🎓 Produto desenvolvido para o **Mestrado Profissional em Educação e Tecnologias Digitais da UniCarioca**, na linha de pesquisa *Gestão Educacional e Tecnologias Digitais*, com piloto na **E. M. Dr. Jorge Miguel Jayme** (Resende, RJ).

---

## 🧭 Como funciona

```mermaid
flowchart LR
    A["🎮 Fluir Leitura<br/>fluência em sala"] -->|ppm por aluno| C[("☁️ Nuvem<br/>Google Sheets")]
    B["✍️ Professor<br/>nível de escrita do mês"] -->|lançamento| C
    C --> D["🧑‍🏫 Coordenação<br/>pendências · comentários · pedidos"]
    C --> E["🏫 Direção<br/>visão da escola · alertas · relatórios"]
    D -->|retorno| B
```

### O ciclo de cada mês

| Etapa | Quem | O que acontece |
|:---:|:---|:---|
| **1** | 🎮 Professor | Toca em **Tirar fluência** na turma e mede a leitura dos alunos no **Fluir Leitura**, pelo menos uma vez no mês |
| **2** | ✍️ Professor | Lança o nível de escrita de cada aluno, com observação e justificativa |
| **3** | 📨 Sistema | O envio percorre a linha do tempo **Enviado → Recebido → Lido** |
| **4** | 🧑‍🏫 Coordenação | Vê quem ainda não lançou, marca como lido e devolve comentários |
| **5** | 🏫 Direção | Cruza escrita e fluência e acompanha a evolução da escola |

📅 **Prazo de lançamento:** até o dia **10 do mês seguinte** (fevereiro, mês de diagnóstico inicial, não tem prazo fixo).

---

## 🚀 Potencialidades

<table>
<tr>
<td width="50%" valign="top">

### ✍️ Para o professor
- Lançamento em **um toque** nos 6 níveis de escrita
- Fluência do mês exibida **ao lado de cada aluno**
- Nível do mês anterior como referência
- **Rascunho automático** no aparelho: nada se perde
- Confirmação visual de **recebido** e **lido**
- Importação da turma direto do **PDF do PGEM**

</td>
<td width="50%" valign="top">

### 🧑‍🏫 Para a coordenação
- Painel de **turmas pendentes** no mês
- Visão **somente leitura** dos lançamentos: quem lança é o professor
- **Comentário por aluno** ou **geral**, com marcadores ("Prioridade fluência", "Indicado reforço"…)
- **Pedido de alteração de nível**: o professor aceita ou mantém
- Cadastro e edição de **alunos novos e transferidos**
- Aceite ou recusa de **pedidos** dos professores
- Gestão de **usuários e senhas**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏫 Para a direção
- A escola inteira com **escrita × fluência cruzadas**
- **Evolução mês a mês** por aluno, turma e turno
- **Alertas** de alunos parados ou em queda
- Turmas em **melhor desenvolvimento**
- **Painel** com indicadores, gráficos e registros por escola, turno ou turma
- **Relatório em PDF** profissional para a Secretaria e **planilha CSV**, num clique

</td>
<td width="50%" valign="top">

### ⚙️ Por dentro
- **PWA instalável** em tablet, celular e computador
- **Funciona sem internet** e sincroniza depois
- Senhas com **hash e sal**; sessão com **token assinado**
- Acesso por **perfil** (professor, coordenação, direção)
- Backend gratuito em **Google Apps Script + Sheets**
- Escala para **dezenas de turmas** e várias escolas

</td>
</tr>
</table>

---

## 📖 Perfis de leitor (CAEd)

| Perfil | Palavras lidas corretamente em 60 s* | O que significa |
|:---|:---:|:---|
| 🟠 **Pré-leitor** | menos de 10 | Ainda não lê corretamente; começa a decodificar letras e palavras |
| 🟡 **Leitor iniciante** | 10 a 19 | Lê algumas palavras, ainda com dificuldade na decodificação e na ortografia |
| 🟢 **Leitor fluente** | 20 ou mais | Domina a decodificação e lê com fluidez e compreensão |

<sub>* Limites ajustáveis pela Direção em Configurações. O valor em palavras por minuto fica como estatística da gestão.</sub>

## 📊 Níveis de escrita

| Sigla | Nível |
|:---:|:---|
| 🟥 **PS** | Pré-silábico |
| 🟧 **SSV** | Silábico sem valor sonoro |
| 🟨 **SCV** | Silábico com valor sonoro |
| 🟩 **SA** | Silábico-alfabético |
| 🟢 **A** | Alfabético |
| 🔵 **O** | Ortográfico |

---

## 📲 Como usar

### Primeiro acesso

1. Abra o app pelo link da escola e toque em **Instalar** (ou *Adicionar à tela inicial*).
2. Entre com o seu **nome completo** e a **senha inicial**:
   - Professor: **turma + ano** → ex.: `5012027`
   - Coordenação e direção: senha informada pela gestão
3. Crie a sua **senha pessoal** (mínimo de 6 caracteres).
4. Confira os seus **dados de perfil**. Eles aparecem nos relatórios.

### Montar a turma

1. Toque na turma → aba **Alunos** → **Importar do PGEM**.
2. Envie o PDF *Boletim do Professor* (ou cole a lista de nomes).
3. Confira a prévia: aprovados vêm marcados; retidos e transferidos, desmarcados.
4. Toque em **Importar**. 🎉

> 🔒 Do boletim, o app lê **somente** número, nome e situação. Notas e faltas são descartadas no próprio aparelho.

### Lançar o mês

1. Aba **Lançamento** → escolha o mês.
2. Toque no nível de cada aluno. Se quiser, abra **Observação e justificativa**.
3. Toque em **Enviar lançamento** e acompanhe o status até **Lido**.

### Sem internet?

Continue lançando normalmente. O app avisa que está **offline**, guarda tudo no aparelho e você envia assim que a conexão voltar.

---

## 🛠️ Instalação (para a escola)

<details>
<summary><b>1 · Servidor (Google Apps Script)</b></summary>

<br>

1. Crie uma planilha Google na conta da escola → **Extensões → Apps Script**.
2. Cole o arquivo `Code.gs` e execute a função **`instalar()`** uma vez.
3. **Implantar → Nova implantação → App da Web**
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
4. Copie a URL que termina em `/exec`.

</details>

<details>
<summary><b>2 · Aplicativo (GitHub Pages)</b></summary>

<br>

1. Envie os arquivos desta pasta para a raiz do repositório.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. Em cerca de um minuto, o app estará no ar em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
4. No app: ⚙️ **Configurações → endereço do servidor → Testar conexão**.

</details>

### 📁 Arquivos

```
📦 fluir-diagnostica
 ┣ 📜 index.html              ← Fluir Diagnóstica (gestão)
 ┣ 🎮 leitura.html            ← Fluir Leitura (jogo Bomba de Palavras)
 ┣ 📜 manifest.webmanifest    ← instalação como app
 ┣ 📜 sw.js                   ← funcionamento offline
 ┣ ⚙️ fluir-config.json       ← endereço do servidor (conta Google da escola)
 ┣ 🖼️ icon.svg · icon-192.png · icon-512.png · icon-maskable-512.png
 ┗ 📘 README.md
```

---

## 🔐 Privacidade e ética

- Os dados ficam na **conta Google da escola** (planilha + Apps Script). Trocar de conta é editar um único arquivo, o `fluir-config.json` (veja `MIGRAR-CONTA.md`).

- Coleta **mínima**: nome, número na chamada, situação e dados pedagógicos.
- Cada perfil vê **somente** o que precisa ver.
- Uso em pesquisa acadêmica **somente após aprovação do Comitê de Ética (CEP)**.

---

## 🗺️ Roteiro

- [x] Servidor na nuvem, login seguro e importação do PGEM
- [x] Lançamento mensal da escrita com status de envio
- [x] Comentários, pedidos e gestão de usuários
- [x] **Fluir Leitura** integrado: fluência enviada direto para a nuvem
- [ ] Nível adaptativo ("acompanhar nível do aluno")
- [x] Ponto de partida: onde o aluno estava na 1ª avaliação × onde está agora (escrita e leitura)
- [x] Painel da coordenação e da direção (visão geral, evolução, registros, pendências)
- [x] Relatórios em PDF e planilha CSV por turma, turno ou escola
- [x] Conversas com réplica e tréplica em comentários e pedidos
- [ ] Trilhas de leitura com textos inspirados no CAEd e no Saeb

---

<div align="center">

<br>

**Ecossistema Fluir**
*Fluir Leitura · Fluir Diagnóstica*

<br>

Idealizado e desenvolvido por
### Prof. Me. Alan Rezende da Silva

<sub>Instituto de Educação de Resende · EDUCAR · Resende, RJ</sub>

<br><br>

<img src="icon.svg" width="56" alt="Fluir">

<br>

**A.R.S. HTML5 GAMES e APPS PEDAGÓGICOS**

<sub>Tecnologia a serviço de quem ensina. Dados a serviço de quem aprende.</sub>

<br>

<sub>© 2027 · Todos os direitos reservados.</sub>

</div>
