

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IContour ](icontour.md) > [IContour - методы ](icontour_methods.md) RemoveContourGaps - Устранить разрывы в контуре | Scroll [ [ [ ](icontoursegment.md "К следующему разделу")](icontour_methods.md "На уровень выше")](icontour_copysegments.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontour.md)

Синтаксис Automation:

BOOL RemoveContourGaps( double Accuracy, BOOL CanInsert, BOOL CanReplace );

Синтаксис COM:

HRESULT RemoveContourGaps( double Accuracy, BOOL CanInsert, BOOL CanReplace, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Входные параметры:

| Accuracy | \- размер разрывов, |
| --- | --- |
| CanInsert | \- разрешение на вставку сегментов, |
| CanReplace | \- разрешение на подмену сегментов. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |