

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Навигация по графическому документу ](cm1745694.md) > [Функции навигации ](navigation_fncts.md) ksSetLightObjType - Установить тип подсветки объекта (light=1 - красный) или (light=0 - зеленый) | Scroll [ [ [ ](ksgetobjectsnamebytype.md "К следующему разделу")](navigation_fncts.md "На уровень выше")](ksshowhidetmpobj.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetLightObjType](ksdocument2d_kssetlightobjtype.md).

Синтаксис:

int LIB_FUNC ksSetLightObjType( reference ref,

unsigned char light );

Входные параметры:

| ref | \- указатель на объект, |
| --- | --- |
| light | \- light - (light=1 - красный) или (light=0 - зеленый). |
  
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