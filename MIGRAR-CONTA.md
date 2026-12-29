# Fluir · passar os dados para a conta da Gestão

Os dados do Fluir ficam **numa planilha Google** e no **Apps Script** ligado a ela.
O app (GitHub) só tem o código: não guarda nenhum dado de aluno.
Para que os dados fiquem com a escola, e não com o professor, a planilha e o servidor precisam estar na **conta Google da Gestão** (de preferência um e-mail institucional da escola, não pessoal).

O endereço do servidor fica num único arquivo do site: **`fluir-config.json`**.
Mudou esse arquivo, todos os tablets e celulares passam a usar o novo servidor sozinhos.

---

## Quando fazer
- O ideal é **antes do piloto** (até 31/01), com a planilha ainda vazia ou só com testes.
- Se já houver lançamentos: escolha um momento sem uso (ex.: fim de semana). O que for lançado entre a cópia e a troca do arquivo fica só na planilha antiga.

## Passo a passo (cerca de 15 minutos)

**1. Professor (conta atual)**
1. Abra a planilha do Fluir → **Compartilhar** → adicione o e-mail da Gestão como **Editor**.

**2. Gestão (conta da escola)**
1. Abra a planilha compartilhada → **Arquivo → Fazer uma cópia**.
   - Nome: `Fluir · E M Dr Jorge Miguel Jayme`
   - Não marque “Compartilhar com as mesmas pessoas”. O script do Apps Script vem junto com a cópia automaticamente.
2. Na cópia: **Extensões → Apps Script**. Confira que o `Code.gs` está lá.
3. **Implantar → Nova implantação** → tipo **App da Web**:
   - Executar como: **Eu** (a conta da Gestão)
   - Quem pode acessar: **Qualquer pessoa**
   - Autorize quando o Google pedir.
4. Copie a URL que termina em **`/exec`**.

**3. Trocar o endereço no site (GitHub)**
1. No repositório, abra **`fluir-config.json`** → lápis (editar).
2. Troque o endereço entre aspas pela URL nova:
   ```json
   {
     "servidor": "https://script.google.com/macros/s/NOVO-ENDERECO/exec"
   }
   ```
3. **Commit changes**. Em cerca de 1 minuto está no ar.

**4. Conferir**
1. Abra o app. Aparece: *“A escola mudou o local dos dados do Fluir. Entre de novo com a sua senha de sempre.”*
2. Entre. **Usuários, senhas, turmas e lançamentos são os mesmos** (vieram na cópia).
3. Em ⚙️ Configurações → **Testar conexão** deve dizer *Conectado*.

**5. Desligar o servidor antigo (professor)**
1. Na planilha antiga: Extensões → Apps Script → **Implantar → Gerenciar implantações → Arquivar**.
2. Guarde a planilha antiga uns dias como cópia de segurança e depois apague, para não ficar dado de aluno na conta pessoal.

## O GitHub também pode ir para a escola (opcional)
O repositório só tem o código. Se a escola quiser tudo em seu nome:
crie uma conta GitHub da escola → no repositório atual, **Settings → Transfer ownership**.
Atenção: o endereço do site muda (`https://CONTA-DA-ESCOLA.github.io/...`) e os tablets precisam abrir e instalar o novo endereço.

## Boas práticas
- A conta da Gestão deve ter **verificação em duas etapas** ligada.
- Pelo menos **duas pessoas da Gestão** devem saber acessar essa conta.
- Nunca compartilhe a planilha com professores: eles usam só o app.
