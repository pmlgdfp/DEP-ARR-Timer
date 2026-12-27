# DEP ARR Timer

Segundos até cada chegada e desde cada partida.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/DEP-ARR-Timer-Manual-PT.pdf)

![DEP ARR Timer](images/dep-arr-timer.png)

## Instalar e usar, em resumo

1. Descarrega [`DEP-ARR-Timer-Setup.exe`](download/DEP-ARR-Timer-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **DEP-ARR-Timer.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFRTIMER` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

## Introdução

### O que é

O **ARR / DEP Timer** é uma régua de 180 segundos. As chegadas descem até ao zero, que é a pista. As partidas sobem a partir dele.

### Para que serve

- Ver se cabe uma partida entre duas chegadas.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`DEP-ARR-Timer-Setup.exe`](download/DEP-ARR-Timer-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`DEP-ARR-Timer.zip`](download/DEP-ARR-Timer.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`DEP-ARR-Timer.dll`](download/DEP-ARR-Timer.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **DEP-ARR-Timer-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **DEP-ARR-Timer.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **DEP-ARR-Timer.dll**.
3. Clica em **DEP ARR Timer** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **DEP-ARR-Timer.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **DEP ARR Timer**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

### Que aeroporto

O plugin trabalha com o aeroporto do teu indicativo: com `LPPT_TWR` é Lisboa, com `EGLL_GND` é Heathrow. Se o indicativo não disser (num centro, por exemplo), usa o aeroporto da pista ativa no EuroScope.

Para escolher à mão escreve `.LFRAIRPORT` e o código ICAO, por exemplo `.LFRAIRPORT EGLL`. `.LFRAIRPORT` sozinho volta ao automático.

## A janela

### O temporizador

![O temporizador](images/dep-arr-timer-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **ARR**: segundos que faltam para a chegada tocar na pista. |
| **2** | **DEP**: segundos desde que a partida começou a descolar. |
| **3** | Um voo, ligado ao segundo onde está. |
| **4** | Puxa para mudar o tamanho. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRTIMER` e carrega em <kbd>Enter</kbd>. A régua aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRTIMER` | Abre ou fecha a régua. |
| `.LFRTIMER 180` | Segundos que a régua mostra. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/DEP-ARR-Timer/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh DEP-ARR-Timer
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
