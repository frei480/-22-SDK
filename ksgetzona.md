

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) ksGetZona - Получить зону текущего чертежа по заданной точке | Scroll [ [ [ ](ksgetzonaw.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](getreferencedocumentpartex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetzona_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetZona](ksdocument2d_ksgetzona.md).

Синтаксис:

int ksGetZona (double x,

double y,

char * zona,

int size);

Входные параметры:

| x, y | \- координаты точки в текущем документе. |
| --- | --- |
| size | \- размер буфера. |
  
Выходной параметр:

| zona | \- буфер для возврата зоны, |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- успешное завершение, |
| --- | --- |
| 0 | \- ошибка (например, точка вне документа или документ - не чертеж), |
| -1 | \- в текущем документе нет разбиения на зоны. |
  
Примечание.

При использовании Unicode следует использовать функцию [ksGetZonaW](ksgetzonaw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |