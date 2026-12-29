# 📋 Security Report Templates

> Templates profissionais de relatórios de segurança usados em auditorias reais.

---

## Sobre

Coleção de templates estruturados para documentar resultados de testes de segurança. Desenvolvidos e aplicados em engajamentos reais — não são modelos genéricos de internet.

**Cobrem três cenários:**
- Relatório executivo de pentest (para diretores e lideranças)
- Relatório técnico de auditoria DevSecOps
- Template de finding individual (para cada vulnerabilidade encontrada)

---

## 📁 Estrutura

```
security-report-templates/
├── pentest-executive-report.md       # Relatório executivo de pentest
├── devsecops-audit-report.md         # Auditoria técnica DevSecOps
├── finding-template.md               # Template de vulnerabilidade individual
└── README.md
```

---

## 📄 Templates

### 1. Relatório Executivo de Pentest
**Arquivo:** `pentest-executive-report.md`

Para apresentar resultados a diretores e C-Level que não precisam de detalhes técnicos. Foco em risco de negócio, impacto financeiro e priorização.

Seções:
- Sumário executivo
- Escopo e metodologia
- Distribuição de risco (gráfico texto)
- Top findings com impacto de negócio
- Roadmap de remediação
- Conclusão

### 2. Relatório Técnico DevSecOps
**Arquivo:** `devsecops-audit-report.md`

Para equipes técnicas. Inclui evidências, trechos de código, comandos de reprodução e recomendações de código.

Seções:
- Sumário técnico
- Escopo e ambiente auditado
- Tabela de findings por severidade
- Detalhamento técnico de cada finding
- Configurações de hardening aplicadas
- Métricas e próximos passos

### 3. Template de Finding Individual
**Arquivo:** `finding-template.md`

Formato padronizado para cada vulnerabilidade encontrada. Inclui tudo que um time de desenvolvimento precisa para entender e corrigir o problema.

Campos:
- ID, título, severidade, CVSS, CWE
- Descrição, impacto, reprodução passo a passo
- Evidências (request/response ou trecho de código)
- Recomendação de correção
- Referências (OWASP, CVE, etc.)

---

## 📊 Métricas reais de uso

Estes templates foram base para relatórios em auditorias que identificaram:

| Achado | Impacto |
|--------|---------|
| CVE-2025-29927 (Next.js) | Bypass de middleware de autenticação |
| SSRF sem validação de host | Acesso a serviços internos |
| Credencial hardcoded em código | Exposição de API key de produção |
| 683 tentativas de brute force bloqueadas | Ataque real em produção |
| 34 colunas com dados pessoais sem controle | Risco LGPD |

---

## 🛠️ Como usar

1. Copie o template desejado
2. Preencha os campos marcados com `[SUBSTITUIR]`
3. Remova seções não aplicáveis
4. Exporte como PDF com `pandoc` ou similar:

```bash
pandoc pentest-executive-report.md -o relatorio.pdf --pdf-engine=wkhtmltopdf
```

---

## ⚠️ Aviso

Os templates contêm campos de exemplo com dados fictícios. Substitua todos antes de compartilhar com clientes.

---

## 🔗 Outros Repositórios

- [`devsecops-toolkit`](https://github.com/chaicoo/devsecops-toolkit) — Scripts, checklists e hardening
- [`pentest-recon-tools`](https://github.com/chaicoo/pentest-recon-tools) — Ferramenta Python de reconhecimento
