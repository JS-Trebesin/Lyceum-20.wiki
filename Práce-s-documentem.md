 # Upravování HTML pomocí Javascriptu

## Označení HTML prvku v Javascriptu


document je označení pro naší webovou stránku (HTML)

### querySelector
pomocí document.querySelector("selectorPrvek") mohu označit HTML prvek, buď pomocí id (#nazev) nebo classy (.nazev) nebo celý prvek (body)

![image](https://user-images.githubusercontent.com/84028625/225417935-f000d07e-1d79-4d3f-89b0-8e5cc27807f0.png)

### getElementByID
pomocí document.getElementByID("prvek") mohu označit prvek pouze pomocí id. querySelector je tedy univerzálnější, u getElementById ale nemusím používat #

![image](https://user-images.githubusercontent.com/84028625/225417666-a08f4eae-f55c-4197-8317-3050cc842b5f.png)


### Jak  u querySelectoru tak u getElementById musí vždy název v závorce odpovídat nastavení z HTML

![image](https://user-images.githubusercontent.com/84028625/225419835-9eda620b-95f2-4b91-b2c0-0a58430d8949.png)

### Název proměnné, pod kterou schováváme označený HTML prvek může ale nemusí být stejný jako jako v HTML
tento název pak používáme v rámci další práce Javascriptu

![image](https://user-images.githubusercontent.com/84028625/225421099-f51ce95d-704d-459d-92a2-d4d735d31d0e.png)

## Úprava zvoleného prvku
### innerText
Pomocí prvek.innerText mohu změnit, nečekaně, jeho text

![image](https://user-images.githubusercontent.com/84028625/225423846-b6d46eb3-ebb9-470d-b90d-883b1dd9f6e2.png)


### style
Podobným způsobem můžeme upravit také CSS daného prvku, využijeme k tomu .style.vlastnost

![image](https://user-images.githubusercontent.com/84028625/225427062-4bbd9218-40d0-43c3-b3d9-fc5f95e3c5a6.png)
