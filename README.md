# RVALT — conhecimento que se conecta

RVALT é um espaço pessoal para notas, memória e projetos, centrado nos **dados locais**. As notas viram uma constelação navegável de ideias conectadas. Em desenvolvimento.

![RVALT — Constelação no desktop e no celular](assets/rvalt-case-rvalt-1-1.jpg)

## O desafio

Notas soltas se perdem. A proposta é enxergar as relações entre elas e manter os dados primeiro no próprio aparelho, e não na nuvem.

## O que eu fiz

- **Interface** — explorar o mapa, selecionar uma nota e ver suas conexões
- **Aplicação** — React e TypeScript
- **Dados** — guardados primeiro no aparelho, com sincronização pelo Supabase

```mermaid
flowchart LR
  U[Notas em Markdown] --> L[Dados locais<br/>no aparelho]
  L --> G[Constelação<br/>React + TypeScript]
  L <-.sincronização.-> S[(Supabase)]
```

![RVALT — busca e nota](assets/rvalt-case-rvalt-2-2.jpg)

## Estado

Alfa. Sincronização e experiência seguem em validação. **Aplicação web · Dados locais · Produto**

---

O código do RVALT é privado. Este repositório é só o estudo de caso.
Mais projetos e contato em **[joaogalvi.tech](https://joaogalvi.tech)**.

<sub>As telas usam notas fictícias.</sub>
