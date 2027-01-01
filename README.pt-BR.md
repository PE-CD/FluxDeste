# FluxDeste

> Repositório independente destinado a registrar, documentar e acompanhar atividades de empacotamento, tradução, testes e contribuições técnicas relacionadas às distribuições GNU/Linux **Debian**, **Arch Linux** e **Gentoo**.

## Escopo e Organização

Documenta contribuições *upstream*, traduções, empacotamento, testes e documentação técnica nos ecossistemas **Debian**, **Arch Linux** e **Gentoo**, mantendo as contribuições externas separadas de estudos, experimentos e configurações pessoais.

> **Nota:** Os exemplos fornecidos servem como referências adaptáveis, não como procedimentos obrigatórios.

## Fora do Escopo

- Não representa oficialmente o **Debian**, o **Arch Linux** ou o **Gentoo**, nem substitui seus canais de contribuição, wikis ou sistemas de rastreamento de bugs.

- Nenhum registro implica aprovação, aceitação ou integração *upstream* sem evidências verificáveis.

- Os procedimentos documentados não constituem requisitos obrigatórios para outros contribuidores.

- Os exemplos não garantem compatibilidade com versões diferentes daquelas documentadas.

## Estrutura do Repositório

```text
FluxDeste/
├── README.md
├── README.pt-BR.md
├── LICENSE
├── LICENSE-DOCS
│
├── debian/
│   ├── packaging/
│   ├── translations/
│   └── testing/
│
├── arch/
│   ├── packaging/
│   └── testing/
│
├── gentoo/
│   ├── packaging/
│   ├── translations/
│   └── testing/
│
├── upstream/
│   ├── debian/
│   ├── arch/
│   └── gentoo/
│
├── docs/
│   ├── en/
│   └── pt-BR/
│
└── personal/
    ├── studies/
    ├── experiments/
    └── configurations/
```

> **Nota:** O Git não rastreia diretórios vazios. Ao implementar essa estrutura, inclua arquivos reais ou pequenos arquivos `README.md` que expliquem a finalidade de cada diretório. Não duplique receitas de empacotamento e patches dentro de `upstream/`; registre referências aos arquivos originais.

## Empacotamento, Tradução e Testes

### Debian

- **Empacotamento:** Pacotes-fonte Debian, metadados de empacotamento no diretório `debian/`, `debhelper`, `dpkg-buildpackage` e `sbuild` para a construção de pacotes.
- **Garantia de Qualidade:** `lintian` para análise estática de pacotes e `piuparts` para testes de instalação, atualização e remoção.
- **Localização e Tradução:** Debian Description Translation Project (DDTP), incluindo a interface web DDTSS, `gettext` e `po-debconf`.
- **Análise de Dependências:** Relações entre pacotes-fonte, pacotes binários e dependências de pacotes.

### Arch Linux

- **Empacotamento:** Arquivos `PKGBUILD`, `makepkg`, metadados de pacotes e patches.
- **Garantia de Qualidade:** `namcap` para análise de arquivos `PKGBUILD` e pacotes.
- **Ambientes de Construção:** Compilações em ambientes *chroot* limpos e validação de pacotes.
- **Integração com Repositórios:** O AUR é um repositório comunitário de receitas de construção de pacotes, não um repositório oficial de pacotes binários; convenções de empacotamento e fluxos de contribuição do AUR.

### Gentoo

- **Empacotamento:** Ebuilds, overlays e patches de pacotes.
- **Gerenciamento de Pacotes:** Portage como gerenciador de pacotes e `emerge` como interface de linha de comando para instalar e construir pacotes.
- **Configuração:** Flags `USE` e configurações específicas de pacotes.
- **Garantia de Qualidade:** `pkgcheck` para verificações de ebuilds e repositórios.
- **Validação de Construção:** Compilação de pacotes, resolução de dependências e testes de instalação.

## Estudos e Experimentos Pessoais

Esta seção contém configurações pessoais, trabalhos experimentais de empacotamento e estudos técnicos que não foram necessariamente submetidos a projetos *upstream*.

Os materiais desta seção devem permanecer claramente distinguíveis das contribuições oficialmente submetidas a projetos externos.

## Registros de Contribuições Upstream

O diretório `upstream/` contém referências e registros de contribuições submetidas a projetos externos. Os registros podem incluir:

- Relatórios de bugs e identificadores de issues.
- Merge requests e pull requests.
- Referências de submissão de patches.
- Submissões de traduções.
- Discussões de revisão e comentários dos mantenedores.
- Registros verificáveis de aceitação ou integração.

Os estados das contribuições devem ser respaldados por referências verificáveis. Submissão, revisão, aceitação e integração devem ser registradas como etapas distintas.

## Documentação Técnica

O diretório `docs/` contém referências técnicas, procedimentos e exemplos destinados a contribuidores com diferentes níveis de experiência.

A documentação deve identificar:

- Ferramentas relevantes e suas finalidades.
- Distribuições e versões compatíveis.
- Dependências de construção e execução.
- Ambientes e procedimentos de teste.
- Limitações conhecidas e restrições de compatibilidade.
- Resultados de verificação e requisitos de reprodutibilidade.

Os exemplos destinam-se à adaptação e ao aprendizado. A documentação oficial dos projetos e suas políticas de contribuição têm precedência.

## Diretrizes de Contribuição

As seguintes diretrizes estão planejadas e serão documentadas à medida que o repositório amadurecer:

- Política para submissão de alterações.
- Convenções para mensagens de commit.
- Requisitos de documentação.
- Evidências mínimas necessárias para declarar os testes concluídos.
- Política de procedência e atribuição de autoria.
- Processo de revisão dos materiais.

## Licenciamento e Manutenção

- **Código e scripts de automação pertencentes ao projeto** (`automation/`, scripts auxiliares): Licenciados sob [`GPL-3.0-or-later`](LICENSE) (SPDX: `GPL-3.0-or-later`).
- **Documentação técnica e guias** (`docs/`, `README.md`, `README.pt-BR.md`): Licenciados sob [`CC-BY-SA-4.0`](LICENSE-DOCS) (SPDX: `CC-BY-SA-4.0`).
- **Materiais de terceiros e metadados de empacotamento** (`PKGBUILD`, `ebuild`, metadados de empacotamento `debian/`, patches e arquivos *upstream*): Devem manter seus termos de licenciamento originais e os requisitos de atribuição de autoria. Sua inclusão não implica relicenciamento sob as licenças padrão do projeto. Não atribua automaticamente a licença do FluxDeste a materiais de terceiros.
- **Mantenedor:** PE-CD ([@PE-CD](https://github.com/PE-CD)).
- **Estado:** Estrutura inicial de documentação em desenvolvimento.

Para maior clareza, `debian/` é o diretório de empacotamento de um pacote-fonte Debian. Ele contém arquivos de controle, regras de construção, patches e outros metadados que podem ter diferentes procedências e licenças.

### Cabeçalhos de Licença SPDX

Inclua o comentário com o identificador SPDX apropriado nos arquivos aplicáveis, quando houver suporte pela sintaxe do formato:

- **Shell:**

```sh
# SPDX-License-Identifier: GPL-3.0-or-later
```

- **Python:**

```python
# SPDX-License-Identifier: GPL-3.0-or-later
```

- **C/C++:**

```c
/*
 * SPDX-License-Identifier: GPL-3.0-or-later
 */
```

- **Markdown:**

```markdown
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
```

Para arquivos como `PKGBUILD` e `ebuild`, utilize comentários compatíveis com suas respectivas sintaxes.

Os cabeçalhos SPDX identificam a licença declarada, mas não comprovam a autoria nem os direitos sobre materiais incorporados.
