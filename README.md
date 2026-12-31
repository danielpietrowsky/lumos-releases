# Lumos

Terminal SSH para macOS, Windows e Linux.

[Baixe a versão mais recente](https://github.com/danielpietrowsky/lumos-releases/releases/latest)

## Conheça o Lumos

![Duas sessões SSH lado a lado com destaque de status e endereços no tema escuro](imagens/terminal.png)

Compare a saída de dois equipamentos no mesmo workspace. As capturas usam equipamentos fictícios e sessões simuladas.

| [Início](imagens/inicio.png) | [Inventário](imagens/inventario.png) |
| --- | --- |
| ![Favoritos, sessões ativas e workspaces salvos](imagens/inicio.png) | ![Equipamentos organizados por grupo e perfil no tema claro](imagens/inventario.png) |

## Instalação

| Plataforma | Instalação |
| --- | --- |
| macOS com Apple Silicon | Abra o DMG e arraste Lumos.app para Aplicativos. |
| Windows x64 | Execute o arquivo EXE e habilite o Cliente OpenSSH. |
| Debian e Ubuntu com interface gráfica | Instale o pacote DEB com o instalador do sistema. |

A partir da versão 0.6.0, o aplicativo verifica atualizações ao abrir, sem exigir uma conta no GitHub. Para atualizar, salve o trabalho, encerre suas sessões SSH e clique em **Atualizar**. No Linux, confirme no instalador do sistema. O modo offline desativa a consulta.

## Verificar um pacote

Baixe o instalador e o arquivo de mesmo nome com a extensão adicional .sig. Na pasta de download, use o OpenSSH com o nome exato do arquivo baixado. Exemplo para o Linux

```sh
arquivo=lumos_0.6.0_all.deb
echo 'lumos ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGc6PP+xrBF+oomMdtr9w0pG02fBBgtJw8/uPU2eFdlR' > lumos-signers
ssh-keygen -Y verify -f lumos-signers -I lumos -n "$arquivo" -s "$arquivo.sig" < "$arquivo"
```

Esta assinatura é verificada pelo atualizador. As versões de teste ainda não têm notarização Apple ou assinatura Authenticode. Os sistemas podem exibir avisos de segurança.

Este repositório distribui os instaladores. Os arquivos ZIP e TAR gerados pelo GitHub contêm a documentação de distribuição. Nunca publique credenciais, inventários ou configurações de equipamentos neste repositório.
