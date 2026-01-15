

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Навигация по графическому документу ](cm1745694.md) > [Функции навигации ](navigation_fncts.md) ksShowHideTmpObj - Скрыть /Показать временный объект в документе | Scroll [ [ [ ](kssetlightobjtype.md "К следующему разделу")](navigation_fncts.md "На уровень выше")](releasereference.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

int LIB_FUNC ksShowHideTmpObj( reference ref,

int show );

Входные параметры:

| ref | \- указатель на объект, |
| --- | --- |
| show | -значение из перечисления [ksShowHideTmpObjTypeEnum](ksshowhidetmpobjtypeenum.md) ksTmpObjHide - скрыть объект, ksTmpObjShow - показать временный объект как обычный объект, ksTmpObjShowPhantom - показать временный объект как фантом. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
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