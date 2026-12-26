# R4 Menu Mod v1.0.1

Menu opcional para Resident Evil 4 no PS Vita, testado no port `BIOHAZ004` versão `00.02`.

## O que está incluído

- Vida infinita
- Munição infinita
- Granadas infinitas de mão, incendiárias e de luz
- Dinheiro infinito

As opções começam desligadas e podem ser ativadas separadamente.

## Correção da versão 1.0.1

A opção de granadas agora reconhece os três tipos. Tenha pelo menos uma do tipo que deseja usar. As granadas de mão e incendiárias foram testadas no PS Vita. A de luz foi verificada em simulação.

Se você já usa a versão anterior, feche o jogo, substitua o arquivo em `ur0:tai/` e reabra o jogo. Mantenha uma única entrada do plugin na configuração.

## Instalação

1. Baixe `r4-menu-mod.suprx` pelo [link da versão 1.0.1](https://github.com/pretin23/RE4-PSVITA/raw/refs/heads/main/downloads/v1.0.1/r4-menu-mod.suprx) e copie-o para `ur0:tai/`.
2. Faça um backup do `config.txt` ativo do taiHEN. Inclua o bloco abaixo. Se a seção `*BIOHAZ004` já existir, acrescente apenas a linha do plugin.

   ```text
   *BIOHAZ004
   ur0:tai/r4-menu-mod.suprx
   ```

3. Feche o jogo e use **Reload taiHEN config.txt** nas configurações do HENkaku. Reabra o jogo e pressione **L + R + SELECT**. Use o direcional para navegar, **X** para alternar e **Círculo** para fechar.

Este download contém o plugin. A instalação do port e dos dados compatíveis é feita separadamente.

**SHA-256 do plugin**  
`36d5f40a2e6f7b06ff9fd67bfe46089019e480e486ca7c4e4a1bb769179e3015`

