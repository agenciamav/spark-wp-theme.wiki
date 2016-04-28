## Colunas

O site utiliza o [Bootstrap](https://getbootstrap.com) como base para o sistema de grades.

Basicamente ele divide o layout em **12** colunas:
![12 colunas](http://dev.themeblvd.com/files/2012/08/sidebar-layouts-2.png)

Para criar **2 colunas**, utilize o seguinte:

```  
   <div class="row">	
        <div class="col-md-6">
            Conteúdo da primeira coluna
        </div>
        <div class="col-md-6">
            Conteúdo da segunda coluna
        </div>
   </div>
```

Para criar **3 colunas**, utilize o seguinte:

```  
   <div class="row">	
        <div class="col-md-4">
            Conteúdo da primeira coluna
        </div>
        <div class="col-md-4">
            Conteúdo da segunda coluna
        </div>
        <div class="col-md-4">
            Conteúdo da terceira coluna
        </div>
   </div>
```

### Ícones

Código:
```
    <div class="media-left">
        <div class="icon">
            <i class="ion-star"></i>
        </div>
    </div>
```
Substitua o trecho **ion-star** pelo ícone desejado.
Lista de ícones [aqui](http://ionicons.com/) 

**Alterar a cor do ícone:**

Adicione o atributo `style="color: #fff;"` com a cor desejada:
```
    <div class="media-left">
        <div class="icon">
            <i class="ion-star" style="color: #fff;"></i>
        </div>
    </div>
```

**Alterar a cor de fundo do ícone:**

Adicione o atributo `style="background: black;"` com a cor desejada no elemento de classe **icon**:
```
    <div class="media-left">
        <div class="icon" style="background: black;">
            <i class="ion-star" style="color: #fff;"></i>
        </div>
    </div>
```

**Alterar tamanho do ícone:**

Adicione o atributo `font-size: 70px;` com o tamanho da fonte desejada no elemento **i**:
```
    <div class="media-left">
        <div class="icon" style="background: black;">
            <i class="ion-star" style="color: aqua; font-size: 70px;"></i>
        </div>
    </div>
```