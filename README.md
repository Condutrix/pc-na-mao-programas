# PC na Mão: programa do computador

O app **PC na Mão** transforma o celular Android em mouse e teclado do computador. Este é o arquivo que o Windows e o Mac abrem para receber os comandos pelo Wi-Fi. Ele é gratuito e feito pela [Agência Colors](https://agenciacolors.digital/).

**O jeito mais fácil:** abra https://agenciacolors.digital/pc no computador. O arquivo certo baixa sozinho e a página mostra o que clicar.

**Página do app:** https://agenciacolors.digital/pc-na-mao/

## Baixar

| Sistema | Arquivo |
|---|---|
| Windows 10 e 11 | [PC-na-Mao-Windows.exe](https://github.com/Condutrix/pc-na-mao-programas/raw/main/PC-na-Mao-Windows.exe) |
| Mac, com macOS 11 ou mais novo (Apple e Intel) | [PC-na-Mao-Mac.dmg](https://github.com/Condutrix/pc-na-mao-programas/raw/main/PC-na-Mao-Mac.dmg) |

No Windows é um arquivo só: não instala nada, não pede senha de administrador e não mexe no firewall. Abriu, funciona. Para tirar, é só fechar e apagar o arquivo (se você ligou "Abrir junto com o Windows", desligue antes).

Versão 1.2.0. Soma SHA-256 de cada arquivo:

```
ac9a418e64b0048fa6e676ffdfce618e93df6ad96980a63361381c2e35ea5ef8  PC-na-Mao-Windows.exe
5db6c081d0a08d62b5a5e645a753f755099ab0cc943b3aaafa40708978044eae  PC-na-Mao-Mac.dmg
```

## Na primeira vez

O programa ainda não tem a assinatura paga da Microsoft nem a da Apple, então os dois sistemas mostram um aviso.

- **Windows:** clique em *Mais informações* e depois em *Executar assim mesmo*.
- **Mac:** leve o PC na Mão para Aplicativos e abra. Se o Mac bloquear, vá em Ajustes do Sistema, Privacidade e Segurança, e clique em *Abrir Mesmo Assim*. Depois ligue o PC na Mão em Acessibilidade, que é a permissão para mover o cursor e digitar.

## Segurança

- Só aceita conexões da rede local.
- No Windows, é o programa que chama o celular na rede local. Ele não abre nenhuma porta no computador.
- O celular só conecta depois de digitar o código de 6 números, ou ler o QR code, que aparece na janela do programa.
- Toda a conversa é cifrada (TLS) e o celular guarda a identidade do computador para não aceitar outro no lugar.
- Cinco códigos errados bloqueiam novos pedidos por um tempo.
- Nada passa por servidor nosso. [Política de privacidade](https://agenciacolors.digital/privacidade-pc-na-mao/).

Achou um problema? Escreva para contato@agenciacolors.digital.

---

**English:** PC na Mão turns an Android phone into the mouse and keyboard of your computer. This is the free companion file for Windows and Mac. On Windows it is a single file: nothing to install, no administrator password, no firewall changes. Easiest way: open https://agenciacolors.digital/pc on the computer.
