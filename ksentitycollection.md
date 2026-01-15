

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) Массив объектов модели(Интерфейсы ksEntityCollection и IEntityCollection) | Scroll [ [ [ ](ksentitycollection_methods.md "К следующему разделу")](kspart.md "На уровень выше")](kspart_updateplacementex.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс массива объектов модели.

| ksEntityCollection | \- интерфейс Automation |
| --- | --- |
| IEntityCollection | \- интерфейс COM |
  
Примечание:

Данный интерфейс можно получить от следующих интерфейсов:

•Интерфейс вырезанного кинематического элемента [ksCutEvolutionDefinition](kscutevolutiondefinition.md) или [ICutEvolutionDefinition](kscutevolutiondefinition.md).

•Интерфейс детали или подсборки в составе сборки [ksPart](kspart.md) или [IPart](kspart.md).

•Интерфейс документа-модели [ksDocument3D](ksdocument3d.md) или [IDocument3D](ksdocument3d.md).

•Интерфейс зеркальной копии [ksMirrorCopyDefinitiont](ksmirrorcopydefinition.md) или [IMirrorCopyDefinitiont](ksmirrorcopydefinition.md).

•Интерфейс объекта Дерева построения [ksFeaturet](ksfeature.md) или [IFeaturet](ksfeature.md).

•Интерфейс операции копирования компонентов сборки по кривой [ksCurvePartArrayDefinitiont](kscurvepartarraydefinition.md) или [ICurvePartArrayDefinitiont](kscurvepartarraydefinition.md).

•Интерфейс операции копирования по кривой [ksCurveCopyDefinitiont](kscurvecopydefinition.md) или [ICurveCopyDefinitiont](kscurvecopydefinition.md).

•Интерфейс операции копирования по окружности [ksCircularCopyDefinitiont](kscircularcopydefinition.md) или [ICircularCopyDefinition](kscircularcopydefinition.md).

•Интерфейс операции копирования по сетке [ksMeshCopyDefinitiont](ksmeshcopydefinition.md) или [ICopyMeshDefinitiont](ksmeshcopydefinition.md).

•Интерфейс параметров вырезанного элемента по сечениям [ksCutLoftDefinitiont](kscutloftdefinition.md) или [ICutLoftDefinitiont](kscutloftdefinition.md).

•Интерфейс параметров запроса к системе [ksRequestInfo3D](ksrequestinfo3d.md) или [IRequestInfo](ksrequestinfo3d.md).

•Интерфейс параметров кинематической поверхности [ksEvolutionSurfaceDefinitiont](ksevolutionsurfacedefinition.md) или [IEvolutionSurfaceDefinitiont](ksevolutionsurfacedefinition.md).

•Интерфейс параметров основания - кинематического элемента [ksBaseEvolutionDefinitiont](ksbaseevolutiondefinition.md) или [IBaseEvolutionDefinitiont](ksbaseevolutiondefinition.md).

•Интерфейс параметров основания - элемента по сечениям [ksBaseLoftDefinition](ksbaseloftdefinition.md) или [IBaseLoftDefinition](ksbaseloftdefinition.md).

•Интерфейс параметров поверхности по сечениям [ksLoftSurfaceDefinition](ksloftsurfacedefinition.md) или [ILoftSurfaceDefinitiont](ksloftsurfacedefinition.md).

•Интерфейс параметров фаски [ksChamferDefinition](kschamferdefinition.md) или [IChamferDefinition](kschamferdefinition.md),

•Интерфейс параметров элемента "скругление" [ksFilletDefinition](ksfilletdefinition.md) или [IFilletDefinition](ksfilletdefinition.md).

•Интерфейс приклеенного кинематического элемента [ksBossEvolutionDefinition](ksbossevolutiondefinition.md) или [IBossEvolutionDefinition](ksbossevolutiondefinition.md).

•Интерфейс приклеенного элемента по сечениям [ksBossLoftDefinition](ksbossloftdefinition.md) или [IBossLoftDefinition](ksbossloftdefinition.md).

•Интерфейс тонкостенной оболочки [ksShellDefinition](ksshelldefinition.md) или [IShellDefinition](ksshelldefinition.md).

•Интерфейс уклона [ksInclineDefinition](ksinclinedefinition.md) или [IInclineDefinition](ksinclinedefinition.md).

Подразделы:

[ksEntityCollection - методы ](ksentitycollection_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |