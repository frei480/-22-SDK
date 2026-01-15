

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [ksEntity - методы ](ksentity_methods.md) GetBodyParts - Получить указатель на интерфейс частей тела | Scroll [ [ [ ](ksentity_getdefinition.md "К следующему разделу")](ksentity_methods.md "На уровень выше")](ksentity_getadvancedcolor.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksentity.md)

Синтаксис Automation:

LPBODYPARTS GetBodyParts();

Синтаксис COM:

LPDISPATCH GetBodyParts();

Возвращаемое значение:

| указатель на интерфейс массива тел [ksBodyParts](ksbodyparts.md) или [IBodyParts](ksbodyparts.md). | \- если объект состоит из частей, |
| --- | --- |
| NULL | \- если объект не имеет частей. |
  
Примечание:o

Метод позволяет получить интерфейс частей тела. Если объект не имеет частей, то метод вернет NULL. Части тела могут быть у операций вырезания.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |