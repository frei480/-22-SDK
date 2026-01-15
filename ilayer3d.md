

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Слои ](cu1735361.md) Интерфейс ILayer3D | Scroll [ [ [ ](ilayer3d_props.md "К следующему разделу")](cu1735361.md "На уровень выше")](ilayergroups3d_add.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс cлоя в 3D.

Иерархия:

IDispatch

[IKompasAPIObject](ikompasapiobject.md)

[ILayer3D](ilayer3d.md)

Интерфейс можно получить у коллекции слоев 3D с помощью свойства [ILayers3D::Layer3D](ilayers3d_layer3d.md) и метода [ILayers3D::Add](ilayers3d_add.md).

Имеет дополнительный интерфейс [IColorParam7](icolorparam7.md), который можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Примечание:

Чтобы новые параметры интерфейса [IColorParam7](icolorparam7.md) слоя [ILayer3D](ilayer3d.md) обновились у объектов модели, нужно вызвать метод [IDocument3DManager::Update](idocument3dmanager_update.md).

Подразделы:

[ILayer3D - свойства ](ilayer3d_props.md)

[ILayer3D - методы ](ilayer3d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |