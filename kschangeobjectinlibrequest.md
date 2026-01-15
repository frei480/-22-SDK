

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksChangeObjectInLibRequest - Изменить фантом или компоненты команд | Scroll [ [ [ ](kschangeobjectinlibrequestw.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](kscalcrasterscalew.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kschangeobjectinlibrequest_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksChangeObjectInLibRequest](ksdocument2d_kschangeobjectinlibrequest.md).

Синтаксис:

int ksChangeObjectInLibRequest (RequestInfo *info, void *phantom);

Входные параметры:

| info | \- указатель на область памяти для замены состава команд, |
| --- | --- |
| phantom | \- указатель на [структуру управления фантомом.](structphantom.md) |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Во время работы функций [Cursor](cursor.md) и [Placement](placement.md) может возникнуть необходимость изменить фантом или компоненты команд. Функция ksChangeObjectInLibRequest позволяет передать изменения в цикл Cursor и Placement. Это может понадобиться для отработки команд пользовательских инструментальных панелей. Предварительно нужно убедиться, что вызов Cursor и требование к Cursor передаются в одном документе. Если какой-либо указатель равен 0, соответствующий параметр не используется. Если оба параметра равны 0, процессы Cursor и Placement прерываются. Это аналогично нажатию Esc.

После завершения функции, вызвавшей останов процесса, управление будет передано в Cursor или Placement, а затем в функцию пользователя, которая вызывала Cursor или Placement.

2\. При использовании Unicode следует использовать функцию [ksChangeObjectInLibRequestW](kschangeobjectinlibrequestw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |