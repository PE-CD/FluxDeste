# Debian-Packaging

Repositório dedicado ao estudo, desenvolvimento, teste e manutenção de pacotes no ecossistema **Debian**. Reúne atividades de empacotamento, análise de dependências, investigação e correção de bugs, aplicação de patches e documentação de fluxos de trabalho com base nas ferramentas e políticas do Debian.

> **Nota:** Este é um repositório pessoal de estudo e contribuições Linux. Não representa oficialmente o projeto Debian nem implica vínculo institucional com a distribuição.

---

## Objetivos do Repositório

- **Empacotamento de Software:** criação e manutenção de arquivos de empacotamento Debian, incluindo `debian/control`, `debian/rules`, `debian/copyright` e outros componentes necessários à construção dos pacotes.
- **Correção de Bugs:** investigação de problemas, análise de código-fonte, depuração e preparação de patches para pacotes existentes.
- **Ambientes de Teste:** utilização de ambientes controlados para construção, análise e verificação de pacotes, incluindo `pbuilder`, `sbuild` e `lintian`.
- **Documentação Técnica:** elaboração de anotações, referências e guias sobre ferramentas, procedimentos e práticas de empacotamento no ecossistema Debian.

---

## Ferramentas e Tecnologias

| Ferramenta | Finalidade |
| :--- | :--- |
| `dpkg-dev` / `debuild` | Ferramentas para preparação, construção e verificação de pacotes-fonte e binários Debian. |
| `dh-make` | Geração de uma estrutura inicial de empacotamento Debian. |
| `debhelper` | Conjunto de ferramentas para automatizar tarefas recorrentes durante a construção de pacotes. |
| `lintian` | Análise de pacotes Debian para identificar problemas de empacotamento e possíveis violações de políticas. |
| `quilt` | Gerenciamento de patches aplicados ao código-fonte durante o processo de empacotamento. |
| `pbuilder` / `sbuild` | Construção de pacotes em ambientes controlados e isolados. |

---

## Estrutura do Repositório

```text
.
├── debian-packaging/
├── debian-bugs/
├── debian-translations/
├── docs/
├── assets/
└── README.md
```

---

## Licenciamento

Os materiais de autoria própria deste repositório são disponibilizados sob os termos da GNU General Public License v3.0 ou posterior (GPL-3.0-or-later), salvo indicação específica em contrário.

Materiais de terceiros devem preservar suas respectivas licenças, atribuições e condições de redistribuição.

Arquivos individuais podem conter identificadores SPDX para indicar suas respectivas licenças.

SPDX-License-Identifier: GPL-3.0-or-later
