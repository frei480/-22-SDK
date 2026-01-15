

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс коллекции проекций отображения модели (Интерфейсы ksViewProjectionCollection, IViewProjectionCollection) ](ksviewprojectioncollection.md) > [Проекции отображения модели в окне (Интерфейсы ksViewProjection, IViewProjection) ](ksviewprojection.md) > [IViewProjection - свойства ](ksviewprojection_props.md) scale - Масштаб отображения модели в окне | Scroll [ [ [ ](ksviewprojection_methods.md "К следующему разделу")](ksviewprojection_props.md "На уровень выше")](ksviewprojection_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksviewprojection.md)

Тип данных: double

Синтаксис Automation:

| scale = iViewProjection.scale | Получить свойство([* ](1.md)) |
| --- | --- |
| iViewProjection.scale = scale | Установить свойство ([* ](1.md)) |
| scale = iViewProjection.GetScale() | Получить свойство ([**](2.md)) |
| iViewProjection.SetScale(scale) | Установить свойство ([**](2.md)) |
  
Примечание:

Масштаб можно установить для любой проекции. Если значение масштаба равно -1, то масштаб отображения будет задан таким образом, чтобы в окне был показан документ целиком.

Если проекция является текущей, SetScale устанавливает нужный масштаб сразу.

Получить масштаб отображения можно для пользовательской проекции, либо для текущей.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |