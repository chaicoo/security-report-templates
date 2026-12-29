# Finding: [SUBSTITUIR — Título da Vulnerabilidade]

**ID:** FIND-001
**Data:** [DD/MM/AAAA]
**Auditor:** [Nome]
**Alvo:** [sistema/aplicação auditada]

---

## Classificação

| Campo | Valor |
|-------|-------|
| **Severidade** | 🔴 Crítica / 🟠 Alta / 🟡 Média / 🟢 Baixa |
| **CVSS v3.1** | [0.0 – 10.0] — [vetor, ex: AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H] |
| **CWE** | [CWE-XXX — Nome] |
| **OWASP** | [ex: A01:2021 – Broken Access Control] |
| **Status** | 🔴 Aberto / 🟡 Em remediação / ✅ Corrigido |

---

## Descrição

[Descreva o problema em linguagem clara. O que está errado, onde está e por que é um problema. Não use jargão desnecessário — alguém do time de desenvolvimento deve entender sem contexto adicional.]

**Exemplo:**
> O endpoint `/api/internal/video-config-queue` processa URLs fornecidas pelo usuário sem validar o host de destino, permitindo que um atacante force o servidor a fazer requisições para sistemas internos ou externos não autorizados.

---

## Impacto

**Para o negócio:**
- [Impacto 1 — ex: Acesso não autorizado a dados de clientes]
- [Impacto 2 — ex: Risco de compliance (LGPD/GDPR)]
- [Impacto 3 — ex: Dano à reputação]

**Técnico:**
- [O que um atacante consegue fazer]
- [Quais sistemas/dados estão em risco]
- [Escala do impacto — afeta 1 usuário ou todos?]

---

## Reprodução

> ⚠️ Executar apenas em ambiente autorizado.

**Pré-requisitos:**
- [ex: Conta de usuário comum (não admin)]
- [ex: Acesso à rede interna]

**Passo a passo:**

1. [Passo 1]
2. [Passo 2]
3. [Passo 3]
4. Observar o resultado: [o que acontece que não deveria]

**Request (se aplicável):**

```http
POST /api/endpoint HTTP/1.1
Host: alvo.com
Authorization: Bearer [TOKEN_USUARIO_COMUM]
Content-Type: application/json

{
  "url": "http://169.254.169.254/latest/meta-data/",
  "param": "valor_malicioso"
}
```

**Response (resultado inesperado):**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": "[conteúdo interno que não deveria ser retornado]"
}
```

---

## Evidência

[Captura de tela, log ou trecho de código que prova o problema.]

**Trecho de código vulnerável** (se for auditoria de código):

```javascript
// arquivo: apps/api/src/routes/example.js — linha 42
const response = await axios.get(req.body.url);  // SSRF: sem validação de host
res.json(response.data);
```

---

## Recomendação

**Correção imediata:**

[O que fazer para fechar a vulnerabilidade.]

**Exemplo de código corrigido:**

```javascript
// Validar o host antes de fazer a requisição
const ALLOWED_HOSTS = ['api.trusted.com', 'cdn.example.com'];
let parsed;
try {
  parsed = new URL(req.body.url);
} catch {
  return res.status(400).json({ error: 'URL inválida' });
}
if (!ALLOWED_HOSTS.includes(parsed.hostname)) {
  return res.status(403).json({ error: 'Host não permitido' });
}
const response = await axios.get(req.body.url);
```

**Controles adicionais recomendados:**
- [ ] Validar esquema (apenas https://)
- [ ] Bloquear IPs privados (127.x, 10.x, 172.16.x, 192.168.x, 169.254.x)
- [ ] Implementar allowlist de domínios
- [ ] Adicionar timeout e limite de tamanho de resposta
- [ ] Logar e monitorar todas as requisições externas

---

## Referências

- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html)
- [PortSwigger SSRF Guide](https://portswigger.net/web-security/ssrf)

---

## Histórico

| Data | Ação | Responsável |
|------|------|-------------|
| [DD/MM/AAAA] | Finding identificado | [Auditor] |
| [DD/MM/AAAA] | Relatório entregue | [Auditor] |
| [DD/MM/AAAA] | Correção implementada | [Dev] |
| [DD/MM/AAAA] | Retest — corrigido | [Auditor] |
