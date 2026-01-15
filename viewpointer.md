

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Размеры и технологические обозначения ](cm1742473.md) > [Функции построения размеров /обозначений ](dims_signs_fncts_common.md) ViewPointer - Создать стрелку направления взгляда | Scroll [ [ [ ](viewpointerw.md "К следующему разделу")](dims_signs_fncts_common.md "На уровень выше")](tolerance.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](viewpointer_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksViewPointer](ksdocument2d_ksviewpointer.md).

Синтаксис:

reference ViewPointer (ViewPointerParam *par);

Выходной параметр:

| par | \- указатель на структуру параметров стрелки направления взгляда [ViewPointerParam](structviewpointerparam.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на стрелку взгляда | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [ViewPointerW](viewpointerw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |