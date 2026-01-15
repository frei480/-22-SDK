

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IExternalTessellationObject ](iexternaltessellationobject.md) > [IExternalTessellationObject - методы ](iexternaltessellationobject_methods.md) SetPlaces - Установить матрицы для отрисовки объекта | Scroll [ [ [ ](iexternaltessellationobject_settessellation.md "К следующему разделу")](iexternaltessellationobject_methods.md "На уровень выше")](iexternaltessellationobject_setfacetmode.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iexternaltessellationobject.md)

Синтаксис Automation:

BOOL SetPlaces( VARIANT places );

Синтаксис COM:

HRESULT SetPlaces( VARIANT places, BOOL * res );

Входные параметры:

| places | \- массив SafeArray типа VT_ARRAY | VT_R8. В массиве может быть передана одна или несколько матриц размером 4*4. Если передано несколько матриц, объект будет отрисован столько раз, сколько передано матриц. Используется для многократной отрисовки одинаковых объектов. Матрицы передаются в виде одномерного массива. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |