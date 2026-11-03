# A sintaxe básica do Markdown

[Ir para à página extra](extra)

[Listas](#listas) | [Imagens](#imagens) | [Código](#bloco-de-código)

## Parágrafos

Acima está um cabeçalho de nivel 2.
Fiz ENTER na linha acima...

Para criar um parágrafo é numa linha em branco

## Listas

Existem listas ordenadas e listas não-ordenadas *********************e*********************

### Listas ordenadas

1. batatas
2. cebolas
   1. gay
   2. test
      1. test2
         1. test3
            1. why is it all a
3. ola
4. sal
5. etc

### Listas não ordenadas

* Bases de Dados
* Matemática
* Estatística

+ STI
  + ADC
    + ACC
      + ABC
        + square
+ LESTI
+ LEEC

- ISE
- ESGHT
- ESEC

## Marcação "em linha"

_texto em itálico_ entre underscore (_) OU entre *asterisco* (*)

__texto em negrito__ entre dois underscores (__) OU entre **dois asteriscos** (**)

texto ``monoespaçado`` (`print("ola mundo")`) entre UM ou DOIS acentos graves (`)

texto ~~rasurado~~ entre dois tils (~~)

## Ligações

Para criar um link é preciso indicar o texto que vai aparecer e o LINK de ligação desta formaa: `[texto](link)`

* [UALG](https://www.ualg.pt)
* [Google search][google]

[google]: https://google.com

## Imagens

Inserir uma imagem é através de um ponto de exclamação (!) antes do link

![markdown](https://m.media-amazon.com/images/I/61kxhurlw6L.jpg)

## Bloco de código

```python
def soma(lista):
    s = sum(lista)
    return s
```

## Citações

> The Markdown Guide is a free and open-source reference guide that explains how to use Markdown, the simple and easy-to-use markup language you can use to format virtually any document.