#Symfony FormCollection with Bootstrap Tags Library

Scrivo la soluzione che ho adottato per utilizzare come da manuale di symfony una form collection per aggiungere tag. Il manuale fa uso di prototype e suggerisce l'aggiunta di 2 bottoni (inserimento e cancellazione) per ogni tag.

Creo l'input per l'inserimento dei tags

`<input class="itags select-tags form-control">`

Inserisco l'elenco in cui prototype caricherà i campi della form collection. 

                `    <ul`
                            `style="display: none"`
                            `class="tags"`
                            `data-prototype="{{ form_widget(form.tags.vars.prototype.tag)|e('html_attr') }}"></ul>`