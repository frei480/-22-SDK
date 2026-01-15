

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerFilterCondition ](ilayerfiltercondition.md) > [ILayerFilterCondition - свойства ](ilayerfiltercondition_props.md) Name - Имя слоя для фильтрации | Scroll [ [ [ ](ilayerfiltercondition_number.md "К следующему разделу")](ilayerfiltercondition_props.md "На уровень выше")](ilayerfiltercondition_haveobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayerfiltercondition.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| Name = iObject.Name | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Name = Name | Установить свойство ([* ](1.md)) |
| Name = iObject.GetName() | Получить свойство ([**](2.md)) |
| iObject.SetName (Name) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Name (&Name) | Получить свойство |
| --- | --- |
| iObject->put_Name (Name) | Установить свойство |
  
Примечание:

1\. При задании условия фильтрации по номеру можно использовать маски. В масках знак «*» заменяет любое количество любых символов. Знак «?» заменяет один любой символ.

2\. После установки нового значения данного свойства состав группы будет автоматически изменен.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |