==========================================================
 HoxManager 2.2.4 - Instalador (Linux amd64)
==========================================================

Conteúdo do pacote:
  installer          Instalador (não requer código-fonte)
  server             Binário principal (ofuscado)
  xray-config.json   Configuração do Xray
  checksums.txt      Hashes SHA256 para verificação
  README.txt         Este arquivo

REQUISITOS
  - Linux x86_64 (amd64)
  - Acesso root
  - Conexão com a internet (instalação do Xray Core)

INSTALAÇÃO
  1) Extraia o ZIP:
       unzip HoxManager-2.2.4-linux-amd64.zip
       cd HoxManager-2.2.4-linux-amd64

  2) (Opcional) Verifique a integridade:
       sha256sum -c checksums.txt

  3) Execute como root:
       chmod +x installer
       sudo ./installer

  4) Gerencie com:
       hox

OBSERVAÇÕES
  - Execute o instalador DENTRO da pasta extraída (ele usa o
    arquivo "server" que está ao lado dele).
  - O instalador valida o SHA256 do binário antes de instalar.
  - Não é necessário Go nem qualquer código-fonte na VPS.

==========================================================
