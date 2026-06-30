# 🔐 Caderno Temático: Segurança da Informação & Cybersecurity

> **Projeto desenvolvido para o Desafio de Projeto da DIO — Explorando o NotebookLM como Ferramenta de Aprendizagem Ativa**

---

## 📌 Contexto e Objetivos

### Por que Segurança da Informação?

Em um mundo cada vez mais digitalizado, a Segurança da Informação deixou de ser um diferencial para se tornar uma necessidade crítica em qualquer organização. Com o aumento exponencial de ataques cibernéticos, vazamentos de dados e ameaças sofisticadas como ransomware e engenharia social, profissionais que dominam esse campo são altamente valorizados no mercado.

Escolhi este tema por já possuir conhecimentos básicos na área e querer aprofundar minha compreensão sobre frameworks, técnicas ofensivas e defensivas, e boas práticas de proteção de infraestruturas digitais.

### 🎯 Objetivos de Estudo

- Compreender os **fundamentos avançados** de Segurança da Informação: CIA Triad, gestão de riscos e conformidade
- Estudar os principais **frameworks e normas** do setor (NIST, ISO 27001, OWASP)
- Aprofundar conhecimentos em **criptografia moderna** e seus casos de uso práticos
- Entender o funcionamento de **ameaças e vetores de ataque** mais comuns (phishing, SQLi, XSS, ransomware)
- Construir um **glossário sólido** de termos técnicos para uso em entrevistas e projetos
- Criar **prompts reutilizáveis** para futuras revisões e estudos com IA

---

## 📚 Curadoria de Fontes

As fontes abaixo foram selecionadas criteriosamente por serem abertas, confiáveis e amplamente reconhecidas na área. Todas foram inseridas no NotebookLM para análise e extração de conhecimento.

| # | Fonte | Descrição | Link |
|---|-------|-----------|------|
| 1 | **NIST Cybersecurity Framework (CSF 2.0)** | Framework oficial do governo americano para gestão de riscos cibernéticos | [nist.gov/cyberframework](https://www.nist.gov/cyberframework) |
| 2 | **OWASP Top 10 (2021)** | Lista oficial das 10 principais vulnerabilidades em aplicações web | [owasp.org/Top10](https://owasp.org/www-project-top-ten/) |
| 3 | **ENISA Threat Landscape 2023** | Relatório da Agência Europeia de Cibersegurança sobre as principais ameaças | [enisa.europa.eu](https://www.enisa.europa.eu/publications/enisa-threat-landscape-2023) |
| 4 | **ISO/IEC 27001:2022 — Overview** | Resumo público da norma internacional de gestão de segurança da informação | [iso.org/isoiec-27001](https://www.iso.org/isoiec-27001-information-security.html) |
| 5 | **Cybersecurity & Infrastructure Security Agency (CISA) — Best Practices** | Guias e recomendações práticas da agência americana de cibersegurança | [cisa.gov/topics/cybersecurity-best-practices](https://www.cisa.gov/topics/cybersecurity-best-practices) |

---

## 🧪 Engenharia de Prompts & "Cicatrizes"

Esta seção documenta o processo real de interação com o NotebookLM — incluindo os prompts utilizados, as respostas obtidas, variações testadas e os obstáculos encontrados.

---

### Prompt 1 — Visão Geral do Framework NIST

**Prompt inicial:**
> *"Com base nos documentos carregados, explique o que é o NIST Cybersecurity Framework e quais são suas funções principais."*

**Resposta obtida:**
O NotebookLM retornou uma explicação bem estruturada, citando as 6 funções do CSF 2.0: **Govern, Identify, Protect, Detect, Respond e Recover**. Trouxe referências diretas às páginas do documento, o que facilitou a validação da informação.

**Variação testada:**
> *"Agora explique como uma pequena empresa poderia implementar o NIST CSF com orçamento limitado."*

**Resultado da variação:**
Mais prático e contextualizado. O modelo conseguiu adaptar o conteúdo para o cenário pedido, sugerindo priorizações nas funções "Identify" e "Protect".

**⚠️ Dificuldade encontrada:**
Na primeira versão do prompt, a resposta foi muito genérica. Foi necessário incluir o contexto ("com base nos documentos carregados") para forçar o modelo a usar as fontes específicas em vez do conhecimento geral.

---

### Prompt 2 — OWASP Top 10

**Prompt inicial:**
> *"Liste as vulnerabilidades do OWASP Top 10 2021 e explique brevemente cada uma delas com exemplos práticos."*

**Resposta obtida:**
Resposta completa com todas as 10 vulnerabilidades. O destaque foi a explicação de **Broken Access Control** (A01) como a mais crítica da lista, com exemplos de IDOR (Insecure Direct Object Reference).

**Variação testada:**
> *"Das vulnerabilidades OWASP, quais são as mais exploradas em ataques reais de acordo com os documentos? Cite casos."*

**Resultado da variação:**
O modelo cruzou informações do OWASP com o relatório da ENISA, gerando uma resposta mais rica. Excelente resultado quando fontes complementares estão no mesmo caderno.

**⚠️ Dificuldade encontrada:**
Ao pedir "casos reais", o NotebookLM às vezes misturava informações dos documentos com conhecimento próprio. Solução: adicionar *"cite apenas com base nas fontes do caderno"* ao final do prompt.

---

### Prompt 3 — Conceitos de Criptografia

**Prompt inicial:**
> *"Explique a diferença entre criptografia simétrica e assimétrica. Quando usar cada uma?"*

**Resposta obtida:**
Boa explicação técnica com exemplos de AES (simétrica) e RSA/ECC (assimétrica). O modelo também introduziu o conceito de **criptografia híbrida**, usada em protocolos como TLS.

**Variação testada:**
> *"Crie uma analogia do cotidiano para explicar a diferença entre chave pública e chave privada para um leigo."*

**Resultado da variação:**
Gerou a analogia do "cadeado e chave": qualquer pessoa pode travar (chave pública), mas só o dono destrava (chave privada). Excelente para uso em apresentações ou treinamentos.

**⚠️ Dificuldade encontrada:**
O prompt técnico inicial gerou uma resposta muito densa para compartilhar com não-técnicos. Aprendizado: **adaptar o público-alvo no prompt** faz grande diferença na qualidade da resposta.

---

### Prompt 4 — Engenharia Social e Phishing

**Prompt inicial:**
> *"Quais são as técnicas de engenharia social mais comuns descritas nos documentos? Como se defender delas?"*

**Resposta obtida:**
Cobriu phishing, spear phishing, vishing e pretexting. A parte de defesa foi enriquecida com recomendações da CISA sobre treinamento de usuários e autenticação multifator (MFA).

**Variação testada:**
> *"Monte um checklist de 10 itens para um usuário comum se proteger de ataques de phishing."*

**Resultado da variação:**
Output direto e extremamente útil. O formato de checklist foi gerado com precisão e pode ser reutilizado em materiais de conscientização corporativa.

**⚠️ Dificuldade encontrada:**
O NotebookLM não gerou o checklist numerado automaticamente na primeira tentativa. Foi preciso especificar *"em formato de lista numerada"* para obter o output formatado corretamente.

---

### Prompt 5 — Gestão de Riscos

**Prompt inicial:**
> *"Explique o processo de gestão de riscos em segurança da informação segundo os frameworks carregados."*

**Resposta obtida:**
Trouxe o ciclo: **Identificação → Análise → Avaliação → Tratamento → Monitoramento**, correlacionando o NIST com a ISO 27001.

**Variação testada:**
> *"Compare como o NIST e a ISO 27001 abordam a gestão de riscos. Quais são as principais diferenças?"*

**Resultado da variação:**
Análise comparativa muito bem construída. Ponto de destaque: o NotebookLM identificou que o NIST é mais prescritivo em controles técnicos, enquanto a ISO 27001 é mais voltada a processos e governança.

**⚠️ Dificuldade encontrada:**
Respostas comparativas tendem a ser longas. Usar *"seja conciso e use tópicos"* no final do prompt ajudou a obter respostas mais diretas e legíveis.

---

## 📖 Miniguia de Estudo — Entrega Final

---

### 1. 📋 Resumos Estruturados

#### 1.1 A Tríade CIA
A base da Segurança da Informação repousa sobre três pilares fundamentais:
- **Confidencialidade:** Garantir que informações sejam acessadas apenas por pessoas autorizadas
- **Integridade:** Assegurar que os dados não sejam alterados de forma não autorizada
- **Disponibilidade:** Garantir que sistemas e dados estejam acessíveis quando necessários

#### 1.2 NIST Cybersecurity Framework 2.0
Composto por 6 funções principais:
1. **Govern** *(novo no CSF 2.0)*: Estabelecer política, papéis e responsabilidades
2. **Identify**: Mapear ativos, riscos e dependências
3. **Protect**: Implementar salvaguardas e controles
4. **Detect**: Monitorar e identificar incidentes
5. **Respond**: Conter e mitigar impactos de incidentes
6. **Recover**: Restaurar operações e aprender com incidentes

#### 1.3 OWASP Top 10 2021 — Resumo
| Posição | Vulnerabilidade | Risco Principal |
|---------|----------------|-----------------|
| A01 | Broken Access Control | Acesso não autorizado a recursos |
| A02 | Cryptographic Failures | Exposição de dados sensíveis |
| A03 | Injection (SQLi, XSS) | Execução de código malicioso |
| A04 | Insecure Design | Falhas arquiteturais |
| A05 | Security Misconfiguration | Configurações padrão inseguras |
| A06 | Vulnerable Components | Dependências desatualizadas |
| A07 | Authentication Failures | Comprometimento de identidade |
| A08 | Software & Data Integrity | Atualizações maliciosas |
| A09 | Logging Failures | Falta de rastreabilidade |
| A10 | SSRF | Requisições forjadas pelo servidor |

#### 1.4 Principais Ameaças (ENISA 2023)
- **Ransomware**: Continua sendo a ameaça #1 para organizações
- **Engenharia Social**: Phishing como vetor de entrada mais comum
- **Ameaças à Cadeia de Suprimentos**: Ataques via fornecedores e terceiros
- **Ataques DDoS**: Crescimento expressivo em setores críticos
- **Desinformação e Deepfakes**: Nova fronteira das ameaças digitais

---

### 2. 📖 Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **APT** (Advanced Persistent Threat) | Ataque sofisticado e prolongado, geralmente patrocinado por estados |
| **Attack Surface** | Conjunto de pontos vulneráveis expostos a possíveis ataques |
| **Blue Team** | Equipe responsável pela defesa e monitoramento de segurança |
| **CERT** | Computer Emergency Response Team — equipe de resposta a incidentes |
| **CVE** | Common Vulnerabilities and Exposures — identificador único de vulnerabilidades |
| **DLP** | Data Loss Prevention — prevenção de vazamento de dados |
| **EDR** | Endpoint Detection and Response — detecção e resposta em endpoints |
| **Exploit** | Código ou técnica que aproveita uma vulnerabilidade |
| **Firewall** | Sistema de controle de tráfego de rede baseado em regras |
| **Hash** | Função matemática unidirecional para verificar integridade de dados |
| **IAM** | Identity and Access Management — gestão de identidades e acessos |
| **IDS/IPS** | Sistemas de Detecção/Prevenção de Intrusão |
| **Lateral Movement** | Técnica de movimentação dentro de uma rede comprometida |
| **MFA** | Multi-Factor Authentication — autenticação em múltiplos fatores |
| **MITM** | Man-in-the-Middle — interceptação de comunicações |
| **Patch** | Atualização de software para corrigir vulnerabilidades |
| **Pentest** | Teste de intrusão autorizado para identificar vulnerabilidades |
| **Phishing** | Fraude para obter informações por meio de engano |
| **PKI** | Public Key Infrastructure — infraestrutura de chaves públicas |
| **Ransomware** | Malware que criptografa dados e exige resgate |
| **Red Team** | Equipe que simula ataques reais para testar defesas |
| **SIEM** | Security Information and Event Management — correlação de eventos |
| **SOC** | Security Operations Center — centro de operações de segurança |
| **SQL Injection** | Inserção de código SQL malicioso em inputs de aplicações |
| **Threat Intelligence** | Inteligência sobre ameaças para antecipar ataques |
| **VPN** | Virtual Private Network — rede privada virtual criptografada |
| **Zero-Day** | Vulnerabilidade ainda desconhecida pelo fabricante |
| **Zero Trust** | Modelo de segurança que não confia em nenhuma entidade por padrão |

---

### 3. 🔁 Prompts Reutilizáveis para Revisões Futuras

Os prompts abaixo foram refinados ao longo do projeto e podem ser usados em qualquer sessão futura no NotebookLM ou outro assistente de IA para revisão do tema.

#### 🟦 Prompts de Revisão Conceitual
```
1. "Explique [CONCEITO] de forma técnica e depois com uma analogia do cotidiano."

2. "Quais são as principais diferenças entre [CONCEITO A] e [CONCEITO B]? Use tópicos e seja conciso."

3. "Crie 5 perguntas de revisão sobre [TEMA] com nível intermediário a avançado, incluindo as respostas."

4. "Resuma os pontos mais importantes do [FRAMEWORK/NORMA] em no máximo 10 tópicos."
```

#### 🟩 Prompts de Aplicação Prática
```
5. "Monte um checklist de [N] itens para implementar [CONTROLE/PRÁTICA] em uma organização."

6. "Descreva um cenário de ataque de [TIPO DE ATAQUE] passo a passo e explique como cada etapa poderia ser detectada ou prevenida."

7. "Como um analista de SOC deveria responder a um incidente de [TIPO DE INCIDENTE]? Descreva o processo."

8. "Quais ferramentas open-source são indicadas para [TAREFA DE SEGURANÇA]? Explique o uso de cada uma."
```

#### 🟨 Prompts de Estudo Comparativo
```
9. "Compare [FRAMEWORK A] com [FRAMEWORK B] em relação a [ASPECTO ESPECÍFICO]."

10. "Qual a evolução de [TEMA] nos últimos 5 anos segundo os documentos? O que mudou?"

11. "De acordo com as fontes, quais são os setores mais afetados por [TIPO DE AMEAÇA] e por quê?"
```

#### 🟥 Prompts de Preparação para Certificações
```
12. "Crie um quiz de 10 questões estilo [CERTIFICAÇÃO: CompTIA Security+, CISSP, CEH] sobre [TEMA]."

13. "Quais conceitos de [TEMA] são mais cobrados em certificações de segurança? Liste em ordem de importância."

14. "Explique [CONCEITO] como aparece no contexto da certificação [NOME DA CERT]."
```

---

## 🛠️ Ferramentas e Tecnologias Utilizadas

- **[NotebookLM](https://notebooklm.google.com/)** — Plataforma de IA para análise e síntese de documentos
- **GitHub** — Repositório e portfólio do projeto
- **Markdown** — Formatação da documentação

---

## 📊 Reflexões Finais

Este projeto demonstrou que ferramentas de IA como o NotebookLM, quando usadas com **engenharia de prompts consciente**, são capazes de transformar a forma como estudamos. Os principais aprendizados foram:

1. **Prompts contextualizados** geram respostas muito mais precisas do que perguntas genéricas
2. **Combinar múltiplas fontes** no mesmo caderno permite que a IA faça conexões que enriquecam o aprendizado
3. **Documentar as "cicatrizes"** (tentativas e erros) é tão valioso quanto o resultado final — mostra o raciocínio por trás da solução
4. **Formatos específicos** (lista, tabela, checklist) no prompt controlam melhor o output da IA

---

## 👤 Autor - Rafael Escariante

Projeto desenvolvido como parte do Bootcamp na **[DIO — Digital Innovation One](https://www.dio.me)**.

📌 *"A segurança não é um produto, é um processo."* — Bruce Schneier

---

*⭐ Se este repositório foi útil para você, deixe uma estrela!*
