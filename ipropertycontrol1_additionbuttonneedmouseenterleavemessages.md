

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl1 ](ipropertycontrol1.md) > [IPropertyControl1 - свойства ](ipropertycontrol1_props.md) AdditionButtonNeedMouseEnterLeaveMessages - Необходимость получать сообщения о наведении/уходе курсора мыши на дополнительных кнопках от данного контрола | Scroll [ [ [ ](ipropertycontrol1_additionbuttonchecked.md "К следующему разделу")](ipropertycontrol1_props.md "На уровень выше")](ipropertycontrol1_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertycontrol1.md)

Тип данных: BOOL

Синтаксис Automation:

| AdditionButtonNeedMouseEnterLeaveMessages = Object.AdditionButtonNeedMouseEnterLeaveMessages | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.AdditionButtonNeedMouseEnterLeaveMessages = AdditionButtonNeedMouseEnterLeaveMessages | Установить свойство ([* ](1.md)) |
| AdditionButtonNeedMouseEnterLeaveMessages = Object.GetAdditionButtonNeedMouseEnterLeaveMessages() | Получить свойство ([**](2.md)) |
| Object.SetAdditionButtonNeedMouseEnterLeaveMessages( AdditionButtonNeedMouseEnterLeaveMessages ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_AdditionButtonNeedMouseEnterLeaveMessages( &AdditionButtonNeedMouseEnterLeaveMessages ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.put_AdditionButtonNeedMouseEnterLeaveMessages( AdditionButtonNeedMouseEnterLeaveMessages ) | Установить свойство ([* ](1.md)) |
  
Входные параметры:

| long BtnID | \- пользовательский идентификатор кнопки. |
| --- | --- |
  
Примечание:

Включение свойства позволит обрабатывать событие [ksProcess2DNotify::GetMouseEnterLeavePoint](ksprocess2dnotify_getmouseenterleavepoint.md).

Это позволит подсвечивать точку в поле 2D документа, положение которой зависит от контрола под курсором.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |