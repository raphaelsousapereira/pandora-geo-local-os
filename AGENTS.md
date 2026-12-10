# Instruções para agentes

<!-- pandora-ci-sustentavel:inicio -->
## Política transversal — CI sustentável (v1.0)

Aplicável a qualquer agente ou desenvolvedor. Git é registro permanente; GitHub Actions é execução de computação, não um requisito para cada edição. Esta política complementa as regras e os portões específicos do projeto.

1. **Validar local primeiro.** Inspecione os workflows e scripts existentes; use o CI local do projeto quando disponível (por exemplo, `tools/ci_local.py` se existir). Em cada revisão, rode os testes relevantes aos arquivos alterados. Antes de integrar ou publicar, cumpra os testes, auditorias de segurança e gates obrigatórios; registre revisão/SHA, comandos, resultados e limitações. Teste pulado, não executado ou falha sem executor não equivale a aprovação.
2. **Economizar gatilhos.** Agrupe alterações relacionadas em commits/PRs coerentes, sem perder rastreabilidade. Não abra, sincronize ou reexecute PRs apenas para disparar CI, nem use o runner remoto como ciclo de tentativa e erro. Evite commits artificiais e deployments redundantes.
3. **Controlar orçamento.** Em repositórios privados, antes de iniciar processamento remoto opcional, confira necessidade, franquia/estado da conta e estimativa de minutos por job (incluindo matrizes e retries). Se a franquia for desconhecida ou esgotada, prefira validação local; não habilite cobrança adicional, runners pagos, aumento de orçamento/plano ou serviços pagos sem aprovação explícita do responsável.
4. **Otimizar workflows sem reduzir cobertura.** Em mudanças de CI, avalie filtros de caminhos/eventos, cancelamento de execuções superadas na mesma branch/PR, cache seguro, tempo limite realista e testes por componente. Preserve verificações exigidas, segurança, release/deploy e compatibilidade; não deixe checks obrigatórios pendentes por filtros. Alterações apenas documentais podem dispensar CI remoto quando a política do projeto permitir e não houver verificação obrigatória afetada. Não use `[skip ci]` para esconder falhas ou contornar gates.
5. **Falhas de infraestrutura.** Se o job não receber executor ou falhar por orçamento/conta, não repita às cegas. Registre o incidente, execute a alternativa autorizada e reporte cobertura incompleta. Não desative proteções do ramo, checks obrigatórios ou auditorias para economizar.
6. **Rastreabilidade e acompanhamento.** Informe consumo remoto estimado e motivo de exceções ao encerrar trabalhos que acionem CI. Revise consumo por repositório/workflow periodicamente; priorize os maiores consumidores. Repositórios novos ou derivados devem receber esta política, sem copiar credenciais ou dados privados.

<!-- pandora-ci-sustentavel:fim -->
