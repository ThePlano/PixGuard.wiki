# Manual de Configuração (1.0.0)

***


## Itens de configuração (IC's) do seu projeto

1. **Código fonte** (todos os arquivos de código do projeto).<br>
2. **Documentação** (como documentos técnicos, guias de uso , README.md, CHANGELOG, WIKI).<br>
3. **Scripts** (scripts de automação, build ou de teste (exemplo: .gitingore, tasks.json, MAKEFILE.md)).<br>
4. **Arquivos de configuração** (arquivos que definem parâmetros de ambientes(exemplo: .env, config.yaml, MAKEFILE.md).<br>
5. **Dependências externas** (como arquivos package.json e libs externas (exemplo: mbedtls)).<br>
6. **Artefatos de build** (arquivos gerados após o processo de build, (exemplo: .jar, .exe, .bin, .elf)).<br>

## Diretrizes para Identificação dos IC's do Projeto


1. **Prefixo/Sufixo de Identificação**: Utilizar diretórios para inclusão de um certo tipo de arquivos (exemplo: docs/, src/, filesys/)<br>
2. **Branches no Git**: Ultilizar nraches para desenvolvimento de novas features, correções ou melhorias, depois serão emrgeadas na branch principal (main) <br>
3. **Tags no Git**: Utilizar tags para identificar versões importantes, alterando seu MAJOR,MINOR e PATCH segundo a documentação do [semver](https://semver.org/lang/pt-BR/)<br>

## Regras para Organização dos IC's no Repositório do Projeto

**Estrutura de Pastas:**

- `src/` - Contém o código-fonte do projeto.
- `docs/` - Contém a documentação do projeto.
- `build/` - Contém artefatos gerados no processo de build.
- `config/` - Contém arquivos de configuração do projeto.
- `CHANGELOG.md:` Contém as alterações de cada versão de forma resumida com base no documento [keepachangelog](https://keepachangelog.com/en/1.1.0/)
- `README.md:` Cada repositório deve conter um arquivo README.md com instruções claras de como configurar, rodar e contribuir no projeto.

## Regras para Controle de Mudanças e Versionamento dos IC's

**Versionamento Semântico (SemVer)**: Usar a convenção de versionamento semântico (major.minor.patch) segundo a documentação do [semver](https://semver.org/lang/pt-BR/)<br>
**Commit, Pull e Merge Requests**:
1. Todo commit deve conter mensagens do que foi realizado sendo claras e descritivas.
2. Pull requests podem ser feitos a qualquer momento para compartilhar um código, porém caso ele seja integrado na branch principal, ou deprecado ele deve ser removido para manter a árvore de alterações limpas.
3. Merge requests podem ser aprovados apenas após a conclusão de um pipeline e revisado por um desenvolvedor especialista

**Versionamento Documental**: Adotar a convenção de versionamento semântico (major.minor.patch), onde:

- Major: Indicado para remodelações completas ou parciais de um texto, incluindo correções significativas no fluxo ou estrutura.
- Minor: Utilizado para ajustes menores ou para incrementar o fluxo principal do documento.
- Patch: Exclusivamente para correções de escrita, como erros gramaticais, ortográficos ou de digitação.
