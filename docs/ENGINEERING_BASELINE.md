# Baseline de engenharia: Aurora Soberana

> Estado registrado a partir da documentação pública do projeto. Não equivale a auditoria independente, certificação ou aprovação de implantação.

## Identificação e maturidade
- **Projeto:** Aurora Soberana
- **Maturidade observada:** Núcleo executável local em evolução
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/aurora-soberana

## Escopo verificável
Núcleo de governança local com negação por padrão, avaliação explícita de políticas e trilha de auditoria encadeada por SHA-256. Não confundir integridade de cadeia de hashes com armazenamento inviolável.

## Arquitetura observável
Python; pacote local; políticas e auditoria SHA-256.

## Instalação e reprodução
Siga o [README](../README.md), os manifestos e as versões fixadas. Registre sistema operacional, runtime, comandos e resultados para cada execução reproduzível.

## Plano mínimo de validação
Executar pytest; testar matriz de permissões, finalidade, classificação, consentimento, adulteração e recuperação da trilha; verificar instalação em CPU sem rede.

## Segurança, privacidade e limites
Definir política de retenção e proteção de logs; SHA-256 não cifra conteúdo; proteger arquivos de auditoria e segredos.

## Critérios para release
- [ ] Instalação limpa reproduzível.
- [ ] Testes e verificações de qualidade executados com logs.
- [ ] Dependências e versões fixadas/revisadas.
- [ ] Limites e riscos documentados.
- [ ] Changelog, versão e instruções de rollback publicados.
- [ ] Evidências sem segredos ou dados sensíveis.

## Manutenção
Atualizar após qualquer mudança de arquitetura ou comportamento. Separar explicitamente o que foi planejado, implementado, testado e validado externamente.
