

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « ViewPointer - пример использования | Scroll |
| --- | --- |
  
void ViewPointer_Example (void)

{

ViewPointerParam par;

memset (&par, 0, sizeof (ViewPointerParam));

par.x1 = 55; par.y1 = 50; // координаты вершины (острия) стрелки

par.x2 = 40; par.y2 = 50; // координаты конечной точки стрелки

par.xt = 40; par.yt = 52; // координаты текста

strcpy(par.str, A); // надпись

reference p = ViewPointer (&par); //параметры стрелки вида

if (ExistObj(p))

LightObj(p, 1);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |