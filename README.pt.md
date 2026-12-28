# DEP ARR Timer

Segundos até cada chegada e desde cada partida.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest) · [Manual em PDF](manual/DEP-ARR-Timer-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-Timer/total?label=downloads)

![DEP ARR Timer](images/dep-arr-timer.png)

## Instalar e usar, em resumo

1. Descarrega [`DEP-ARR-Timer-Quick.exe`](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest/download/DEP-ARR-Timer-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRTIMER` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **ARR / DEP Timer** é uma régua de 180 segundos. As chegadas descem até ao zero, que é a pista. As partidas sobem a partir dele.

### Para que serve

- Ver se cabe uma partida entre duas chegadas.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`DEP-ARR-Timer-Quick.exe`](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest/download/DEP-ARR-Timer-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`DEP-ARR-Timer-Setup.exe`](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest/download/DEP-ARR-Timer-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`DEP-ARR-Timer.zip`](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest/download/DEP-ARR-Timer.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`DEP-ARR-Timer.dll`](https://github.com/pmlgdfp/DEP-ARR-Timer/releases/latest/download/DEP-ARR-Timer.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **DEP-ARR-Timer-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **DEP ARR Timer** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **DEP-ARR-Timer-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **DEP-ARR-Timer-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **DEP-ARR-Timer.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **DEP-ARR-Timer.dll**.
3. Clica em **DEP ARR Timer** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **DEP-ARR-Timer-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **DEP-ARR-Timer-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **DEP ARR Timer**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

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

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh DEP-ARR-Timer
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
