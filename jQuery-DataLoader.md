Plugin jQuery para carregar dados na interface através de JSON.  

# Dependências
Este plugin necessita da biblioteca [jQuery](https://jquery.com/) para funcionar.

# Como usar
Os dados são carregados na interface através de um objeto JSON `{ chave: valor }`, onde chave é o valor do atributo `name` da tag HTML a ser selecionada e valor o seu valor correspondente.

## Exemplo 1
Para preencher o valor da tag `input` do formulário:  
```
<form>
    <input type="text" name="nome" />
</form>
```  
Deve-se utilizar o código:
```  
$(document).ready(function(){
    $('form').dataloader({ nome: 'Lorem Ipsum' });
});
```