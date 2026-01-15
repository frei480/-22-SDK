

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksGetCurvePerpendicularByT - Получить угол нормали к кривой в заданной точке по параметру кривой | Scroll [ [ [ ](ksgeteditmacrovisibleregime.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](kseditviewobject.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

double LIB_FUNC ksGetCurvePerpendicularByT( reference curve,

double t )

Входные параметры:

| curve | \- указатель на кривую, |
| --- | --- |
| t | \- параметр кривой. |
  
Возвращаемое значение:

Функция возвращает угол нормали к кривой в заданной точке по параметру кривой (0 - 360 градусов). В случае неудачи возвращается -1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |