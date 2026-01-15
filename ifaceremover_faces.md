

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Поверхности ](bc2288197.md) > [Интерфейс ISurfaceContainer ](isurfacecontainer.md) > [ISurfaceContainer - свойства ](isurfacecontainer_props.md) > [Интерфейс IFaceRemover ](ifaceremover.md) > [IFaceRemover - свойства ](ifaceremover_props.md) Faces - Массив граней в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ifaceremover_savebody.md "К следующему разделу")](ifaceremover_props.md "На уровень выше")](ifaceremover_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifaceremover.md)

Тип данных: VARIANT

Синтаксис Automation:

| Faces = Object.Faces | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.Faces = Faces | Установить свойство ([* ](1.md)) |
| Faces = Object.GetFaces() | Получить свойство ([**](2.md)) |
| Object.SetFaces( Faces ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Faces( &Faces ) | Получить свойство |
| --- | --- |
| Object.put_Faces( Faces ) | Установить свойство |
  
Примечание.

Свойство позволяет устанавливать и получать грани операции. Если возвращается один объект, то тип VARIANT-а будет VT_DISPATCH, если возвращается несколько объектов, то тип VARIANT-а будет VT_ARRAY | VT_DISPATCH.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |