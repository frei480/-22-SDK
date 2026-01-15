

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Математические функции ](math_fncts_common.md) ksIsCurveClosed - Проверить, замкнута ли указанная кривая | Scroll [ [ [ ](ksispointinsidecontour.md "К следующему разделу")](math_fncts_common.md "На уровень выше")](ksgetcurvepointprojectionex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksispointinsidecontour_ksiscurveclosed_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksIsCurveClosed](ksdocument2d_ksiscurveclosed.md).

Синтаксис:

int ksIsCurveClosed (reference p);

Входной параметр:

| p | \- указатель на кривую. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- кривая замкнута, |
| --- | --- |
| 0 | \- кривая разомкнута, |
| -1 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |