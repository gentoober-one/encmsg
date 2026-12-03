# ENCMSG

Envie mensagens OpenPGP pelo terminal, leia blocos colados e assine textos públicos com a identidade do seu GnuPG.

## Instalação no Linux

Requer Bash, GnuPG, Python 3 e utilitários GNU. Para consultar o manual e usar Tab, instale também os pacotes da sua distribuição que fornecem `man` e `bash-completion`.

```bash
git clone https://github.com/gentoober-one/encmsg.git
cd encmsg
./instalar
export PATH="$HOME/.local/bin:$PATH"
```

Abra `man encmsg` para consultar as flags. No Bash com bash-completion ativo, digite `encmsg --` e pressione Tab duas vezes. Se a sessão atual ainda não o carregar, rode `source completamento/encmsg` na pasta do projeto. Com `XDG_DATA_HOME` personalizado, inclua o subdiretório `man` no seu `MANPATH`.

## Primeiro uso

Selecione sua chave pessoal pelo e-mail, ID ou fingerprint. O programa lembra a identidade no chaveiro atual. Se sua chave privada estiver em um arquivo de backup, importe esse arquivo uma vez com `gpg --import ARQUIVO` antes de selecionar a identidade.

```bash
encmsg --identity voce@exemplo.com
```

**Novo contato.** Importe a chave pública, confira os nomes e e-mails com `-l` e peça ao titular a fingerprint primária completa por um canal independente. Digite esse valor quando `--verify` pedir. A correspondência permite certificar localmente a chave usando sua identidade.

```bash
encmsg --import contato.asc
encmsg -l
encmsg --verify contato@exemplo.com
```

**Envio e leitura.** Execute o primeiro comando, digite quantas linhas quiser e pressione Ctrl+D em uma linha vazia. Entregue o bloco PGP resultante ao contato. Para ler uma mensagem recebida, execute o segundo comando e cole o bloco até a linha `-----END PGP MESSAGE-----`.

```bash
encmsg --send contato@exemplo.com
encmsg --read
```

Para assinar, incluir uma cópia para você e salvar o bloco criptografado:

```bash
encmsg --send ana@exemplo.com bia@exemplo.com --sign --self > mensagem.asc
encmsg --read mensagem.asc
```

O GnuPG verifica as assinaturas presentes. O `encmsg` informa no terminal a fingerprint primária de cada assinatura válida ou avisa quando a mensagem não tem assinatura. Compare a fingerprint por um canal independente. O texto claro só é liberado após o sucesso do GnuPG e fica em memória durante a leitura. Redirecionar a saída de `--read` para um arquivo salva esse texto.

## Assinatura de uma publicação

```bash
encmsg --sign anuncio.txt > anuncio.asc
gpg --verify anuncio.asc
```

O texto de `anuncio.asc` permanece legível. Para verificar a assinatura, o leitor precisa da chave pública do autor e deve conferir sua fingerprint por um canal independente. Para compartilhar sua chave pública, use `encmsg --export > autor.asc`.

## Testes

Execute `./testes` como usuário comum. A suíte gera identidades descartáveis em diretórios temporários e exercita confiança, envio, leitura e assinatura. Para usar outro chaveiro nas operações normais, defina `GNUPGHOME`.

## Anúncio de publicação

```text
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

Publicação do encmsg 1.0.0 para Linux

O encmsg envia, lê e assina mensagens OpenPGP pelo terminal usando o GnuPG.
Esta publicação inclui o manual em português, o completamento do Bash e testes com chaveiros temporários.

Repositório: https://github.com/gentoober-one/encmsg
SHA-256 do executável encmsg: 3d1215fbcc4cfe081b69d968747279fbddeb8625b31aec518e7575bd78857db7
Assinado por gentoober com o próprio encmsg.
-----BEGIN PGP SIGNATURE-----

iQGzBAEBCgAdFiEEHLJ8k9+INfr7PI9mak/rRMym3WAFAmsPsJEACgkQak/rRMym
3WDtrgwAtj0NKJ83SwsCQsqMnLSnspC51jmXYs240U6saggjVQFd6ejd/YgyL5gz
6BUtAXGz4jGQUqOvOOVZtmALv3z2grK7UCg0ZTjRWptVfHsFGyne8EyNdSIqog+n
MJa6gxMBNwhCOIbdv78X6afQYGAFiNHGD9fegezejqO3g9StjNMblKO72Q1QLtMR
ti93OIxSCjIO4rPgaa3TOOkn3A8TkYqInXkcv12Om8nthjkPe1T/c2fpKuqelhB6
7qrmt+KGDBg5UEvzxwgCmeRChoHehwm5vHYGqLnIG9xWG47nFrJv02H3Rmv9HNvS
k6ATYBRhLdGUo0MEWw+JdiHPuGG5g1udBuiX72UFFZz/BGaAy2J96+cgsw+dxPDW
rt7We5JMtv2ygCc7ivdjUIvMypgD8G14iLp6bHQia0XppKZFdiW3n6XukZ35VONn
DVvB0oNe1zNOFWJPH/+wPrzCLruYqx3CAKrTjMSEPNAg+E4xoTYVFvFACDgZG+B5
addR/SKx
=qdEe
-----END PGP SIGNATURE-----
```
