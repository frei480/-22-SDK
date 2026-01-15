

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) ksColouring - Создать фоновую заливку цветом | Scroll [ [ [ ](kscolouringex.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](hatchex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscolouring_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksColouring](ksdocument2d_kscolouring.md).

Синтаксис:

int ksColouring (unsigned long color);

Входной параметр:

| color | \- цвет заливки. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Заливка - составной объект. Объекты вида, вводимые между операторами ksColouring и [EndObj](endobj.md), принадлежат заливке и образуют ее границу. EndObj возвращает указатель на заливку.

2\. Если color = -1 или 0xFFFFFFFF - создается заливка цветом фона документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |