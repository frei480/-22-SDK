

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Линия разреза/сечения (Интерфейс ksCutLineParam) ](kscutlineparam.md) > [ksCutLineParam - методы ](kscutlineparam_methods.md) SetpMathPoint - Установить указатель на интерфейс динамического массива точек ломаной линии ksDynamicArray типа POINT_ARR | Scroll [ [ [ ](kscutlineparam_setptextline.md "К следующему разделу")](kscutlineparam_methods.md "На уровень выше")](kscutlineparam_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscutlineparam.md)

Синтаксис Automation:

BOOL SetpMathPoint (LPDISPATCH pMathPoint);

Входной параметр:

| pMathPoint | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа POINT_ARR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Массив точек ломаной состоит из начальной точки, точек излома и конечной точки.

Смотрите также: [ksMathPointParam](ksmathpointparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |