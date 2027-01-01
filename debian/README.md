<p align="center">
  <img src="assets/logo.png" alt="Marca Pessoal" width="180">
</p>

<h1 align="center">Empacotamento Debian</h1>

<p align="center">
  <a href="https://www.debian.org/"><img src="https://img.shields.io/badge/Debian-D70A53?style=for-the-badge&logo=debian&logoColor=white" alt="Debian"></a>
  <a href="https://www.kernel.org/"><img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"></a>
  <a href="https://www.gnu.org/software/bash/"><img src="https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="Shell Script"></a>
</p>

Repositório dedicado ao estudo, desenvolvimento e manutenção de pacotes no ecossistema **Debian**. Utilizado para testes de empacotamento, resolução de bugs, análise de dependências e documentação de fluxos de trabalho segundo o *Debian Policy Manual*.

> **Nota:** Este é um repositório pessoal de estudo e trabalho; não possui vínculo oficial com o projeto Debian.

---

## Objetivos do Repositório

- **Empacotamento de Software:** Criação e manutenção de arquivos e receitas de build (`debian/control`, `debian/rules`, `debian/copyright`, etc.).
- **Correção de Bugs:** Diagnóstico, depuração e aplicação de *patches* em pacotes existentes.
- **Laboratório de Testes:** Ambientes isolados para compilação e verificação de integridade de pacotes (`pbuilder`, `sbuild`, `lintian`).
- **Documentação:** Anotações técnicas e guias práticos sobre ferramentas e boas práticas da comunidade Debian.

---

## Ferramentas e Tecnologias

| Ferramenta | Finalidade |
| :--- | :--- |
| `dpkg-dev` / `debuild` | Compilação e construção do pacote |
| `dh-make` / `debhelper` | Automação e padronização dos scripts de compilação |
| `lintian` | Análise estática e verificação de conformidade com as políticas do Debian |
| `quilt` | Gerenciamento de *patches* no código-fonte original (*upstream*) |
| `pbuilder` / `sbuild` | Compilação em ambientes limpos de chroot |

---

## Estrutura do Repositório

```text
.
├── assets/             # Recursos visuais do repositório
├── packages/           # Fontes e arquivos de empacotamento
├── tests/              # Scripts e rotinas de validação automatizada
├── docs/               # Guias, anotações de estudo e referências técnicas
└── README.md           # Documentação principal do repositório
```

---

## Licença

[PENDENTE: informar identificador SPDX, ex.: GPL-3.0-or-later ou MIT]
