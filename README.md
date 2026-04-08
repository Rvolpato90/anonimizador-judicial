# Anonimizador de Documentos Judiciais

Ferramenta web para anonimização automática de dados pessoais em documentos judiciais brasileiros. O processamento é 100% local — nenhum dado é enviado ao servidor.

## O que faz

O anonimizador detecta e substitui automaticamente:

| Dado | Substituição |
|------|-------------|
| Nomes de pessoas físicas | `[NOME_PROTEGIDO]` |
| CPF | `[CPF_PROTEGIDO]` |
| RG | `[RG_PROTEGIDO]` |
| OAB | `[OAB_PROTEGIDO]` |
| Endereços completos | `[ENDERECO_PROTEGIDO]` |
| E-mails | `[EMAIL_PROTEGIDO]` |
| Telefones | `[TELEFONE_PROTEGIDO]` |
| Termos da lista customizada | `[DADO_PROTEGIDO]` |

**Não são anonimizados:** CNPJ, nomes de empresas, datas, valores monetários, números de processos.

## Como funciona

A detecção de nomes opera em três camadas:

1. **Nomes após títulos** — Identifica nomes precedidos de Dr., Dra., Sr., Sra., etc.
2. **Partes do processo** — Detecta nomes após identificadores como RECLAMANTE, RECORRENTE, AUTOR, etc.
3. **Nomes em caixa alta** — Reconhece sequências de nomes próprios em maiúsculas (padrão comum em peças judiciais).

A base de nomes inclui aproximadamente 200 nomes e sobrenomes brasileiros frequentes (fonte: Censo IBGE). 

## Lista customizada (por documento)

O anonimizador inclui um campo para inserir termos sensíveis específicos de cada documento (nomes, apelidos, CIDs). Esses termos são processados com prioridade máxima antes das detecções automáticas.

## Privacidade

Todo o processamento ocorre no navegador do usuário (client-side). O texto nunca é transmitido a um servidor externo. 

## Autoria

Desenvolvido por **Renata Volpato**.
