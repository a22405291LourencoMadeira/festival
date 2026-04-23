# festival

Descreva aqui as alterações/correções que fez


festival/urls.py
- Adicionada rota dias/ que estava em falta mas era referenciada no menu.

festival/views.py
- Adicionado Dia e Concerto aos imports.
- Corrigida a concerto_view com a query Concerto.objects.get(id=id).
- Adicionada a palcos_view que não existia.

templates/festival/palcos.html
- Corrigido o link de cada concerto que estava vazio.

templates/festival/dias.html
- Criado o template em falta para a página de dias.