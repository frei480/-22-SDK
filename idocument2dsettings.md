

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) Интерфейс IDocument2DSettings | Scroll [ [ [ ](idocument2dsettings_props.md "К следующему разделу")](adjstment.md "На уровень выше")](idocumentsettings.md "К предыдущему разделу") |
| --- | --- |
  
Настройки графического документа.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDocumentSettings](idocumentsettings.md)

[IDocument2DSettings](idocument2dsettings.md)

Описание:

Настройки могут быть для текущего документа (можно получить у документа) и для новых документов (можно получить у приложения).

Примечание:

1\. Данный интерфейс можно получить от интерфейса документа [IKompasDocument](ikompasdocument.md) с помощью свойства [IKompasDocument::DocumentSettings](ikompasdocument_documentsettings.md) с последующим использованием метода IUnknown QueryInterface для преобразования от интерфейса [IDocumentSettings](idocumentsettings.md) к данному интерфейсу.

2\. Данный интерфейс можно получить от интерфейса настроек чертежа [IDrawingDocumentSettings](idrawingdocumentsettings.md) и интерфейса настроек фрагмента [IFragmentDocumentSettings](ifragmentdocumentsettings.md) с помощью метода IUnknown QueryInterface.

Подразделы:

[IDocument2DSettings - свойства ](idocument2dsettings_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |