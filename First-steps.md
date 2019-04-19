Once you installed Interrogatório ([click here to see the instructions](https://github.com/alvelvis/Interrogat-rio#how-to-install)), you can navigate to ([http://localhost:8000/interrogar-ud](http://localhost:8000/interrogar-ud)) and start querying your corpus and revising it.

First of all, you might want to add your corpus to the environment. You can do that by either copying the file to the [/interrogar-ud/conllu](https://github.com/alvelvis/Interrogat-rio/blob/master/interrogar-ud/conllu) folder, or adding it via the hyperlink "Acessar repositório dos arquivos UD" (access UD files repository), on the /interrogar-ud/ homepage footer.

Once you uploaded a corpus to Interrogatório, you can begin querying it.

On the right side of the /interrogar-ud/ page, you'll see a block of contents with instruction on how to use the different searching criteria, from the first criterion to the fourth one. You can edit these criteria descriptions by editing the file [/interrogar-ud/criterios.txt](https://github.com/alvelvis/Interrogat-rio/blob/master/interrogar-ud/criterios.txt), although you will only be able to edit their actual code inside the file [/cgi-bin/interrogar_UD.py](https://github.com/alvelvis/Interrogat-rio/blob/master/cgi-bin/interrogar_UD.py). Also, remember to edit the file [/interrogar-ud/max_crit.txt](https://github.com/alvelvis/Interrogat-rio/blob/master/interrogar-ud/max_crit.txt) in order to raise or lower the max number of criteria users can pick (the default number is 4, as we have for now coded 4 searching criteria in [/cgi-bin/interrogar_UD.py](https://github.com/alvelvis/Interrogat-rio/blob/master/cgi-bin/interrogar_UD.py)).

You can find a description of the 4 searching criteria in the next Wiki page, [Query criteria](Query-criteria).

Once you built your search pattern, you can choose whether you will store the query results in your local repository or you are just testing a command, by picking "Teste" or "Salvar" on the searching page.