#Symfony FormCollection with Bootstrap Tags Library

Scrivo la soluzione che ho adottato per utilizzare come da manuale di symfony una form collection per aggiungere tag. Il manuale fa uso di prototype e suggerisce l'aggiunta di 2 bottoni (inserimento e cancellazione) per ogni tag. In questo Wiki invece utilizzo un input di inserimento di questo tipo 👍 https://bootstrap-tagsinput.github.io/bootstrap-tagsinput/examples/

Creo l'input per l'inserimento dei tags

`<input class="itags select-tags form-control">`

Inserisco l'elenco in cui prototype caricherà i campi della form collection (nascondo l'elenco per non renderlo visibile nella view). 

`<ul style="display: none" class="tags" data-prototype="{{ form_widget(form.tags.vars.prototype.tag)|e('html_attr') }}"></ul>`

Creo le funzioni JS per la manipolazione degli input


`var $collectionHolder;`
                    `var $adder = $('.itags');`

                    jQuery(document).ready(function () {
                        // Get the ul that holds the collection of tags
                        $collectionHolder = $('ul.tags');


                        $collectionHolder.data('index', $collectionHolder.find(':input').length);
                       //Evento Bootstrap Tags
                        $adder.on('beforeItemAdd', function (e) {

                            addTagForm($collectionHolder, e.item);
                        });
                        $adder.on('beforeItemRemove', function (e) {

                            removeTagForm($collectionHolder, e.item);

                        });
                    });
                    function addTagForm($collectionHolder, item) {

                        var prototype = $collectionHolder.data('prototype');

                        var index = $collectionHolder.data('index');

                        var newForm = prototype.replace(/__name__/g, index);
                        //aggiungo il value all'input
                        newForm = newForm.replace('<input', '<input value="' + item + '"');

                        $collectionHolder.data('index', index + 1);

                        var $newFormLi = $('<li></li>').append(newForm);
                        $collectionHolder.append('<li>' + newForm + '</li>');

                    }
                    function removeTagForm($collectionHolder, item) {

                        $("input[value='" + item + "']").parent('li').remove();

                    }