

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksCalcRasterScale - Рассчитать масштаб для вставки растра в прямоугольник заданных габаритов | Scroll [ [ [ ](kscalcrasterscalew.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](ksapproximationcurve.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCalcRasterScale](ksdocument2d_kscalcrasterscale.md).

Синтаксис:

double ksCalcRasterScale (const char* fileName, double w, double h);

Входные параметры:

| fileName | \- полный путь к файлу, |
| --- | --- |
| w | \- ширина габаритного прямоугольника, |
| h | \- высота габаритного прямоугольника. |
  
Возвращаемое значение:

| значение масштаба | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |