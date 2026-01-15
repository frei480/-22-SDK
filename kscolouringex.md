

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Графические примитивы ](gr_primits_fncts_common.md) ksColouringEx - Создать фоновую заливку цветом | Scroll [ [ [ ](ksconicarc.md "К следующему разделу")](gr_primits_fncts_common.md "На уровень выше")](kscolouring.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kscolouringex_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksColouringEx](ksdocument2d_kscolouringex.md).

Синтаксис:

reference ksColouringEx (unsigned long color, reference group);

Входные параметры:

| color | \- цвет заливки, |
| --- | --- |
| group | \- группа, образующая границу заливки. |
  
Возвращаемое значение:

| указатель на заливку | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если color = -1 или 0xFFFFFFFF, то создается заливка цветом фона документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |