# Win32 Low-Level Keyboard Hook (PoC)

![C](https://img.shields.io/badge/Language-C-00599C?style=flat-square&logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity%20%26%20Win32%20API-darkred?style=flat-square)

Prova de conceito (PoC) desenvolvida em C para estudo prático da arquitetura de mensagens do Windows (`Win32 API`) e funcionamento de hooks de teclado em baixo nível.

> **Aviso Legal e Ético**  
> Este projeto foi desenvolvido **exclusivamente para fins educacionais e pesquisa em Segurança da Informação**. O código não implementa técnicas de ofuscação, persistência no sistema ou exfiltração remota de dados, operando estritamente em console local para fins de demonstração. O autor não se responsabiliza pelo uso indevido das informações aqui apresentadas.

---

## Objetivo do Estudo
Compreender como o sistema operacional Windows processa eventos de entrada de hardware e como aplicações legítimas (e maliciosas) interceptam chamadas de teclado antes que cheguem à janela em foco, servindo como base para análise comportamental e defesa (*Blue Team*).

## Arquitetura e Funcionamento
- **Instalação do Hook:** Utiliza a função `SetWindowsHookEx` com o identificador `WH_KEYBOARD_LL` para registrar uma rotina de callback global na cadeia de eventos de teclado.
- **Processamento de Eventos:** A função `hook_proc` analisa estruturas `KBDLLHOOKSTRUCT` em eventos `WM_KEYDOWN` e `WM_SYSKEYDOWN`.
- **Filtragem e Mapeamento:** Evita registros duplicados consecutivos da mesma tecla e traduz *Virtual-Key Codes* específicos (como `VK_BACK`, `VK_RETURN`, `VK_SPACE` e modificadores) para saída legível no console.
- **Loop de Mensagens:** Mantém a thread ativa por meio de `GetMessage` para escutar continuamente as interrupções do sistema.

## Como Compilar e Executar

### Pré-requisitos
- Sistema Operacional Windows
- Compilador C (GCC via MinGW-w64)

### Compilação
No terminal, dentro da pasta do projeto, execute:
```bash
gcc keylogger.c -o keylogger.exe
