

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы видов, слоев, запроса к системе ](cc1711812.md) Запрос к системе (Интерфейс ksRequestInfo) | Scroll [ [ [ ](ksrequestinfo_props.md "К следующему разделу")](cc1711812.md "На уровень выше")](kslayerparam_init.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров запроса к системе.

Аналог данных параметров при использовании API экспортных функций - [RequestInfo](structrequestinfo.md).

Примечания:

1\. Данный интерфейс позволяет установить параметры процесcов:

[ksDocument2D::ksCursor](ksdocument2d_kscursor.md);

[ksDocument2D::ksPlacement](ksdocument2d_ksplacement.md);

[ksDocument2D::ksCommandWindow](ksdocument2d_kscommandwindow.md).

2\. Методами данного интерфейса можно получить/изменить:

•строку или идентификатор строки приглашения,

•строку или идентификатор строки заголовка окна,

•строку меню или идентификатор меню состава команд,

•строку с именем стандартного курсора или идентификатор курсора,

•признак динамического запроса,

•идентификатор приложения (dll), в котором размещены ресурсы процесса,

•функцию обратной связи процесса.

3\. Указатель на интерфейс можно получить при помощи метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md).

4\. В случае динамического запроса функция обратной связи вызывается по перемещению курсора. В случае статического запроса функция обратной связи вызывается по щелчку мыши.

Смотрите также:[ KompasObject](kompasobject.md)

Подразделы:

[RequestInfo - свойства ](ksrequestinfo_props.md)

[RequestInfo - методы ](ksrequestinfo_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |