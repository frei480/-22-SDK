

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа с видами ](cm1826821.md) > [Функции работы с видами ](views_fncts_common.md) ksCreateSheetStandartViewsW - Создать стандартные ассоциативные виды (Unicode) | Scroll [ [ [ ](kscreatesheetremoteview.md "К следующему разделу")](views_fncts_common.md "На уровень выше")](kscreatesheetstandartviews.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksCreateSheetStandartViews](ksdocument2d_kscreatesheetstandartviews.md).

Синтаксис:

int LIB_FUNC ksCreateSheetStandartViewsW (AssociationViewParamW *par,

unsigned int bitVector,

double dx,

double dy);

Входные параметры:

| par | \- структура параметров ассоциативного вида [AssociationViewParam](structassociationviewparam.md), |
| --- | --- |
| bitVector | \- набор [типов стандартных видов](standartviewtypes.md), которые нужно создать, |
| dx | \- расстояние между видами по горизонтали, |
| dy | \- расстояние между видами по вертикали. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Последний из созданных видов становится текущим.

2\. При использовании ANSI следует использовать функцию [ksCreateSheetStandartViews](kscreatesheetstandartviews.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |