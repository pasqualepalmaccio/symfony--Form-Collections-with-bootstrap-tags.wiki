#Symfony FormCollection with Bootstrap Tags Library

Scrivo la soluzione che ho adottato per utilizzare come da manuale di symfony una form collection per aggiungere tag. Il manuale fa uso di prototype e suggerisce l'aggiunta di 2 bottoni (inserimento e cancellazione) per ogni tag.


 <input class="itags select-tags form-control">

                    <ul
                            style="display: none"
                            class="tags"
                            data-prototype="{{ form_widget(form.tags.vars.prototype.tag)|e('html_attr') }}">

</ul>