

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Конвертация в дополнительные форматы (Интерфейсы ksAdditionFormatParam, IAdditionFormatParam) ](ksadditionformatparam.md) > [IAdditionFormatParam - свойства ](ksadditionformatparam_props.md) configuration - Выбранная конфигурация | Scroll [ [ [ ](ksadditionformatparam_createlocalcomponents.md "К следующему разделу")](ksadditionformatparam_props.md "На уровень выше")](ksadditionformatparam_comment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksadditionformatparam.md)

Тип данных: VARIANT

Синтаксис Automation:

| configuration = Object.configuration | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.configuration = configuration | Установить свойство ([* ](1.md)) |
| configuration = Object.GetConfiguration() | Получить свойство ([**](2.md)) |
| Object.SetInheritVisible( configuration ) | Установить свойство ([**](2.md)) |
  
Примечание:

Свойство используется при загрузке файлов SolidWorks в функции I[Document3D::LoadFromAdditionFormat](ksdocument3d_loadfromadditionformat.md) (ksIDocument3D::LoadFromAdditionFormat).

Значение может быть следующих типов:

•VT_I4 - индекс конфигурации, начиная с 0.

•VT_BSTR - строковое имя конфигурации,

•VT_EMPTY - загружать текущую конфигурацию.

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |