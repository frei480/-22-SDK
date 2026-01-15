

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IPlane3D ](iplane3d.md) > [IPlane3D - свойства ](iplane3d_props.md) > [Интерфейс IPlane3DTangentToFace ](iplane3dtangenttoface.md) > [ Интерфейс IPlane3DUnhistoried](iplane3dunhistoried.md) > [IPlane3DUnhistoried - методы](iplane3dunhistoried_methods.md) SetPlacement - Установить положение плоскости | Scroll [ [ [ ](irestoredsurface.md "К следующему разделу")](iplane3dunhistoried_methods.md "На уровень выше")](iplane3dunhistoried_getplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplane3dunhistoried.md)

Синтаксис Automation:

BOOL SetPlacement( VARIANT Place );

Синтаксис COM:

HRESULT SetPlacement( VARIANT Place, BOOL * Result );

Входные параметры

Place - Матрица, задающая положение плоскости.

Примечание:

Элементы матрицы передаются в виде одномерного массива из 16 элементов SafeAttray типа (VT_ARRAY | VT_R8).

Матрица имеет размер 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |