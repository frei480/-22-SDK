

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) GetReferenceDocumentPartEx - Получить указатель на объект оформления чертежа | Scroll [ [ [ ](ksgetzona.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](getreferencedocumentpart.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetReferenceDocumentPartEx](ksdocument2d_ksgetreferencedocumentpartex.md).

Синтаксис:

reference GetReferenceDocumentPartEx (unsigned char t, int sheetNumb);

Входные параметры:

| t | \- [Тип объекта оформления чертежа](sheetobjtypes.md). |
| --- | --- |
| sheetNumb | \- зависит от типа получаемого объекта оформления чертежа: для t=0 sheetNumb - номер листа, начиная с 1, для t=1 sheetNumb не используется, для t=2 sheetNumb не используется, для t=3 sheetNumb не используется, для t=4 sheetNumb - номер спецификации, начиная с 1; 0 - текущая спецификация, для t=5 sheetNumb не используется, для t=6 sheetNumb - номер листа, начиная с 1. |
  
Возвращаемое значение:

| указатель на объект выбранного типа | \- в случае удачного завершения, |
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