# OSONE — Downloads e atualizações

Este repositório existe por um motivo só: **guardar os instaladores do OSONE e servir a
atualização automática do aplicativo instalado.** Não há código-fonte aqui, e nunca haverá.

O código do OSONE é privado. Os instaladores são públicos — é o que permite que o app já
instalado continue se atualizando sozinho, sem precisar de senha, token ou login.

## Baixar o OSONE

Vá em **[Releases](../../releases/latest)** e escolha o arquivo do seu sistema:

| Sistema | Arquivo |
|---|---|
| Windows | `OSONE-G5-Setup-<versão>.exe` |
| Linux | `OSONE-G5-<versão>.AppImage` |
| Android | `OSONE-G5-<versão>.apk` |

## Atualização automática

Quem já tem o OSONE instalado não precisa fazer nada: o próprio app verifica se há versão
nova aqui, baixa e instala. Os arquivos `latest.yml` e `latest-linux.yml` que aparecem em cada
release são o que o app lê para descobrir isso — eles não servem para download manual.

## Por que os instaladores ficam separados do código

As Releases do GitHub herdam a visibilidade do repositório: num repositório privado, baixar um
instalador exigiria autenticação. O aplicativo instalado não tem como se autenticar — e embutir
uma credencial nele seria pior, porque qualquer pessoa poderia extraí-la e usar para acessar o
código privado.

Separando as duas coisas, o código fica fechado e o instalador fica acessível a quem é de
direito: quem usa o programa.

## Problemas ou dúvidas

Este repositório não acompanha issues. Use os canais de suporte do OSONE.
