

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы формообразующих операций ](int_operation.md) > [Вырезанный кинематический элемент (Интерфейс ksCutEvolutionDefinition, ICutEvolutionDefinition) ](kscutevolutiondefinition.md) > [ICutEvolutionDefinition - методы ](kscutevolutiondefinition_methods.md) ChooseParts - Получить указатель на интерфейс для работы с областью применения для компонентов | Scroll [ [ [ ](kscutevolutiondefinition_getpathlength.md "К следующему разделу")](kscutevolutiondefinition_methods.md "На уровень выше")](kscutevolutiondefinition_choosebodies.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscutevolutiondefinition.md)

Синтаксис Automation:

LPDISPATCH ChooseParts();

Синтаксис COM:

LPCHOOSEBODIES ChooseParts();

Возвращаемое значение:

|  | \- указатель на интерфейс для работы с областью применения для компонентов [ksChooseParts](kschooseparts.md) или [IChooseParts](kschooseparts.md). |
| --- | --- |
  
Примечание.

Интерфейс можно получить только для операции в сборке.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |