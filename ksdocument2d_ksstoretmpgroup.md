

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Группы объектов ](bt1732733.md) ksStoreTmpGroup - Вставить временную группу в документ (группа "рассыпается") | Scroll [ [ [ ](ksdocument2d_ksviewgetobjectarea.md "К следующему разделу")](bt1732733.md "На уровень выше")](ksdocument2d_ksselectgroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [StoreTmpGroup](storetmpgroup.md).

Синтаксис Automation:

long ksStoreTmpGroup (long group);

Входной параметр:

| group | \- указатель на группу. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Временные объекты не записываются в документ и на экране не отображаются. Они сохраняются только до конца работы создающей их библиотечной команды. Временная группа чаще всего служит для отрисовки фантомного изображения и используется в качестве параметров в методах [ksDocument2D](ksdocument2d_ksplacement.md) и [ksDocument2D::ksCursor](ksdocument2d_kscursor.md). Метод [ksDocument2D::ksStoreTmpGroup](ksdocument2d_ksstoretmpgroup.md) записывает все объекты временной группы в документ (т.е. фиксирует их). Сама же группа получает статус постоянной.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |