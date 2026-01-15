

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - свойства ](ksdocument3d_properties.md) enableRollBackFeaturesInCollections - Выдавать в коллекциях объекты, исключенные указателем в дереве | Scroll [ [ [ ](ksdocument3d_filename.md "К следующему разделу")](ksdocument3d_properties.md "На уровень выше")](ksdocument3d_drawmode.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Тип данных: BOOL

Синтаксис Automation:

| enable = iDocument3D.enableRollBackFeaturesInCollections | Получить свойство ([* ](1.md)) |
| --- | --- |
| iDocument3D.enableRollBackFeaturesInCollections = enable | Установить свойство ([* ](1.md)) |
| enable = document.GetenableRollBackFeaturesInCollections() | Получить свойство([**](2.md)) |
| document.SetenableRollBackFeaturesInCollections(enable) | Установить свойство([**](2.md)) |
  
Примечание:

По умолчанию объекты, исключенные с помощью указателя (зеленая полоска) дерева, не выдаются. Свойство используется для получения исключенных объектов дерева, которые можно использовать для изменения положения указателя в дереве.

См. функции [ksDocument3D::GetRollBackFeature](ksdocument3d_getrollbackfeature.md) и [ksDocument3D::SetRollBackFeature](ksdocument3d_setrollbackfeature.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |