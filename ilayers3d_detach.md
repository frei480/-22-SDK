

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


| [API интерфейсов. Версия 7](applicate.md) > [Сервисные функции ](service.md) > [Слои ](cu1735361.md) > [Интерфейс ILayers3D ](ilayers3d.md) > [ILayers3D - методы ](ilayers3d_methods.md) Detach - Отсоединить слой | Scroll [ [ [ ](ilayergroups3d.md "К следующему разделу")](ilayers3d_methods.md "На уровень выше")](ilayers3d_attach.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayers3d.md)

Синтаксис Automation:

BOOL Detach( ILayer3D * PVal );

Синтаксис COM:

HRESULT Detach( ILayer3D * PVal, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| PVal | \- указатель на интерфейс слоя [ILayer3D](ilayer3d.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- Полный путь к библиотеке на диске. |
| --- | --- |
  
Примечание:

1\. Интерфейс слоя отсоединяется от коллекции, слой при этом из документа не удаляется.

2\. Метод работает только для коллекции слоев группы [ILayerGroup3D](ilayergroup3d.md), если она не является динамической.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |