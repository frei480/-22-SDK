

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


| [API интерфейсов. Версия 7](applicate.md) > [Управление изображением модели](view_managment.md) > [Интерфейс IViewProjectionManager](iviewprojectionmanager.md) > [IViewProjectionManager - методы](iviewprojectionmanager_methods.md) AddUnfoldProjection - Добавить проекцию отображения - развертка | Scroll [ [ [ ](iviewprojectionmanager_setmatrix3d.md "К следующему разделу")](iviewprojectionmanager_methods.md "На уровень выше")](iviewprojectionmanager_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iviewprojectionmanager.md)

Синтаксис Automation:

LPDISPATCH AddUnfoldProjection( VARIANT place );

Синтаксис COM:

HRESULT AddUnfoldProjection( VARIANT place, IViewProjection7 * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс проекции /*IViewProjection7*/ |
| --- | --- |
  
Входные параметры:

| Place | \- динамический массив SAFEARRAY double (VT_ARRAY | VT_R8), |
| --- | --- |
  
Примечания:

В массиве должны лежать 16 элементов, которые представляют собой матрицу размера 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |