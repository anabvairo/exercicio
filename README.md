# Genially AI Builder: guia e solução para navegação confiável

Este workspace contém uma auditoria dos projetos Genially enviados e um kit prático para criar exercícios interativos sem travas de continuidade.

## Entregáveis

- `tools/genially_audit.py`: script que decodifica os exports ZIP e mapeia slides, activities, widgets e ações.
- `relatorios/auditoria-projetos.md`: achados consolidados dos 4 projetos enviados.
- `relatorios/auditoria/*.audit.json`: evidência detalhada por projeto.
- `relatorios/guia-pratico-ai-builder.md`: estudo aplicado sobre possibilidades, limites e estratégia de criação.
- `templates/prompts-ai-builder.md`: biblioteca de prompts para AI Builder.
- `templates/template-exercicio-navegacao.md`: contrato de arquitetura para exercícios robustos.
- `templates/checklist-qa.md`: roteiro de validação manual e publicada.
- `camada-externa/`: controlador opcional de estado/navegação para cenários em que o Genially puro não resolve revisão/refação.

## Como repetir a auditoria

```powershell
python tools\genially_audit.py --input projetos-genially --output relatorios\auditoria
```

O script preserva os ZIPs originais e gera apenas relatórios.

