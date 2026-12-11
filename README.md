# Central de Ajuda OAK: dados treinados (REPOSITÓRIO PRIVADO)

O que o assistente aprendeu e a base de conhecimento montada no laboratório, exportados pelo próprio plugin
(*Central de Ajuda → Configuração → Levar para outro ambiente*). Gerado em 2026-12-11 (Central de Ajuda 0.34.0).

| Arquivo | Conteúdo |
|---|---|
| `ajuda-pacote-completo.json` | Tudo, sem os dados [Demo]: assuntos (categorias), modelos de artigo, **350 artigos** (base, guias de ensino e um artigo por documento da qualidade), formulários do portal, regras dos formulários, o que foi ensinado em "Treinar o assistente", expressões do mascote, ideias de melhoria, sistemas e ajustes (inclui quais assuntos do assistente estão ligados). |
| `ajuda-pacote-ensino.json` | Só os artigos de ensino dos plugins (guias e trilhas "Usando o CRM / Customer 360 / Central de Chamados / Qualidade 360"). |

## Como importar (laboratório ou produção)
1. No GLPI de destino, com a Central de Ajuda instalada e ativa: *Central de Ajuda → Configuração → Levar para outro ambiente*.
2. Em "Importar no outro GLPI", escolha o arquivo `.json` e as partes a trazer (importe **Assuntos** junto com **Artigos**).
3. Escolha "criar o que falta" (não sobrescreve) ou "atualizar". Tudo é casado pelo nome, então reimportar não duplica.
4. Ligue os assuntos em *O assistente conversa com* e use "Sincronizar agora" em *Base de conhecimento dos assuntos*.

## Cuidados
- **Privado:** os artigos vêm da base real e trazem nomes de clientes e de pessoas, e-mails, endereços internos e trechos de documentos da qualidade. Não torne este repositório público.
- Chaves de IA e senhas **não** entram no pacote.
- Artigos de documentos ([Demo] ou não vigentes) ficam de fora; os da qualidade são regerados no destino por `plugins/qualidade360/tools/artigos_base.php`.
