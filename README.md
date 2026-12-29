Last updated: 2026-12-29

# مكتبة terria_catalog للغة APL

مكتبة terria_catalog للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `terria_catalog`.

## التثبيت

```
عمار مكتبة تحميل terria_catalog
```

أو من داخل مشروعك:

```apl
استورد terria_catalog
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `terria_catalog`، فلازم تكون متسطبة:

```
pip install terria-catalog
```

## الكلمات اللي بتضيفها

**242 عنصراً عربياً** (الدوال: 228، الثوابت: 14).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_إعداد_تيريا_كاتالوج_إعداد` | `terria_catalog.config.TerriaCatalogConfig` | دالة |
| `مكتبة_اجينت_تولس_تول_سبيك` | `terria_catalog.agent.tools.ToolSpec` | دالة |
| `مكتبة_اجينت_تولس_تول_سبيك_ستشيما` | `terria_catalog.agent.tools.ToolSpec.schema` | دالة |
| `مكتبة_اجينت_تولس_جلب_تول` | `terria_catalog.agent.tools.get_tool` | دالة |
| `مكتبة_اجينت_تولس_شغّل_تول` | `terria_catalog.agent.tools.run_tool` | دالة |
| `مكتبة_اجينت_تولس_يكسبورت_ستشيماس` | `terria_catalog.agent.tools.export_schemas` | دالة |
| `مكتبة_اجينت_ديف_ديف_كاتالوجس` | `terria_catalog.agent.diff.diff_catalogs` | دالة |
| `مكتبة_اجينت_ديف_كاتالوج_ديف` | `terria_catalog.agent.diff.CatalogDiff` | دالة |
| `مكتبة_اجينت_ديف_كاتالوج_ديف_إلى_قاموس` | `terria_catalog.agent.diff.CatalogDiff.to_dict` | دالة |
| `مكتبة_اجينت_ديف_كاتالوج_ديف_سوماري` | `terria_catalog.agent.diff.CatalogDiff.summary` | دالة |
| `مكتبة_اجينت_ديف_ميمبير_تشانج` | `terria_catalog.agent.diff.MemberChange` | دالة |
| `مكتبة_اجينت_ديف_ميمبير_تشانج_إلى_قاموس` | `terria_catalog.agent.diff.MemberChange.to_dict` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون` | `terria_catalog.agent.session.CatalogSession` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_أضف_عنصر` | `terria_catalog.agent.session.CatalogSession.add_item` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_إنشاء_جمّع` | `terria_catalog.agent.session.CatalogSession.create_group` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_احذف_عنصر` | `terria_catalog.agent.session.CatalogSession.remove_item` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_افتح` | `terria_catalog.agent.session.CatalogSession.open` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_بريفيو_تشانجيس` | `terria_catalog.agent.session.CatalogSession.preview_changes` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_بوبليش` | `terria_catalog.agent.session.CatalogSession.publish` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_تجاهل_تشانجيس` | `terria_catalog.agent.session.CatalogSession.discard_changes` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_جلب_عنصر` | `terria_catalog.agent.session.CatalogSession.get_item` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_حدّث_عنصر` | `terria_catalog.agent.session.CatalogSession.update_item` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_ديسكريب` | `terria_catalog.agent.session.CatalogSession.describe` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_رولباك` | `terria_catalog.agent.session.CatalogSession.rollback` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_ريوردير` | `terria_catalog.agent.session.CatalogSession.reorder` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_سيرتش` | `terria_catalog.agent.session.CatalogSession.search` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_فاليدات` | `terria_catalog.agent.session.CatalogSession.validate` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_قائمة_جراوبس` | `terria_catalog.agent.session.CatalogSession.list_groups` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_قائمة_عناصر` | `terria_catalog.agent.session.CatalogSession.list_items` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_قائمة_معلومات_سيكتيونس` | `terria_catalog.agent.session.CatalogSession.list_info_sections` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_موف_عنصر` | `terria_catalog.agent.session.CatalogSession.move_item` | دالة |
| `مكتبة_اجينت_سيسيون_كاتالوج_سيسيون_هيستوري` | `terria_catalog.agent.session.CatalogSession.history` | دالة |
| `مكتبة_اجينت_كلي_مين` | `terria_catalog.agent.cli.main` | دالة |
| `مكتبة_اجينت_مكب_سيرفير_بويلد_سيرفير` | `terria_catalog.agent.mcp_server.build_server` | دالة |
| `مكتبة_اجينت_مكب_سيرفير_سيسيون_فروم_ينف` | `terria_catalog.agent.mcp_server.session_from_env` | دالة |
| `مكتبة_اجينت_مكب_سيرفير_مين` | `terria_catalog.agent.mcp_server.main` | دالة |
| `مكتبة_ترانساكتيون_ترانساكتيون` | `terria_catalog.transaction.Transaction` | دالة |
| `مكتبة_ريجيستري_جلب_ميمبير_كلاس` | `terria_catalog.registry.get_member_class` | دالة |
| `مكتبة_ريجيستري_ريجيستير` | `terria_catalog.registry.register` | دالة |
| `مكتبة_ريجيستري_ريجيستيريد_أنواع` | `terria_catalog.registry.registered_types` | دالة |
| `مكتبة_ريليس_ذاكرة_مؤقتة_ينفاليداتور` | `terria_catalog.release.CacheInvalidator` | دالة |
| `مكتبة_ريليس_ذاكرة_مؤقتة_ينفاليداتور_ينفاليدات` | `terria_catalog.release.CacheInvalidator.invalidate` | دالة |
| `مكتبة_ريليس_ريليس` | `terria_catalog.release.Release` | دالة |
| `مكتبة_ريليس_ريليس_ماناجير` | `terria_catalog.release.ReleaseManager` | دالة |
| `مكتبة_ريليس_ريليس_ماناجير_بوبليش` | `terria_catalog.release.ReleaseManager.publish` | دالة |
| `مكتبة_ريليس_ريليس_ماناجير_حدّث` | `terria_catalog.release.ReleaseManager.update` | دالة |
| `مكتبة_ريليس_ريليس_ماناجير_حمّل` | `terria_catalog.release.ReleaseManager.load` | دالة |
| `مكتبة_ريليس_ريليس_ماناجير_رولباك` | `terria_catalog.release.ReleaseManager.rollback` | دالة |
| `مكتبة_ريليس_ريليس_ماناجير_هيستوري` | `terria_catalog.release.ReleaseManager.history` | دالة |
| `مكتبة_ريليس_نو_وب_ذاكرة_مؤقتة_ينفاليداتور` | `terria_catalog.release.NoOpCacheInvalidator` | دالة |
| `مكتبة_ريليس_نو_وب_ذاكرة_مؤقتة_ينفاليداتور_ينفاليدات` | `terria_catalog.release.NoOpCacheInvalidator.invalidate` | دالة |
| `مكتبة_ستوراج_أساس_اكتب_نتيجة` | `terria_catalog.storage.base.WriteResult` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند` | `terria_catalog.storage.base.StorageBackend` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_اقرأ` | `terria_catalog.storage.base.StorageBackend.read` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_اقرأ_دوكومينت` | `terria_catalog.storage.base.StorageBackend.read_document` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_اقرأ_فيرسيون` | `terria_catalog.storage.base.StorageBackend.read_version` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_اكتب` | `terria_catalog.storage.base.StorageBackend.write` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_اكتب_دوكومينت` | `terria_catalog.storage.base.StorageBackend.write_document` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_ريستور_فيرسيون` | `terria_catalog.storage.base.StorageBackend.restore_version` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_قائمة_فيرسيونس` | `terria_catalog.storage.base.StorageBackend.list_versions` | دالة |
| `مكتبة_ستوراج_أساس_ستوراج_باكيند_يكسيستس` | `terria_catalog.storage.base.StorageBackend.exists` | دالة |
| `مكتبة_ستوراج_أساس_ستوريد_دوكومينت` | `terria_catalog.storage.base.StoredDocument` | دالة |
| `مكتبة_ستوراج_أساس_وبجيكت_فيرسيون` | `terria_catalog.storage.base.ObjectVersion` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج` | `terria_catalog.storage.s3.S3Storage` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_اقرأ` | `terria_catalog.storage.s3.S3Storage.read` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_اقرأ_دوكومينت` | `terria_catalog.storage.s3.S3Storage.read_document` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_اقرأ_فيرسيون` | `terria_catalog.storage.s3.S3Storage.read_version` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_اكتب` | `terria_catalog.storage.s3.S3Storage.write` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_اكتب_دوكومينت` | `terria_catalog.storage.s3.S3Storage.write_document` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_ريستور_فيرسيون` | `terria_catalog.storage.s3.S3Storage.restore_version` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_قائمة_فيرسيونس` | `terria_catalog.storage.s3.S3Storage.list_versions` | دالة |
| `مكتبة_ستوراج_س_3_S_3_ستوراج_يكسيستس` | `terria_catalog.storage.s3.S3Storage.exists` | دالة |
| `مكتبة_ستوراج_لوكال_لوكال_ستوراج` | `terria_catalog.storage.local.LocalStorage` | دالة |
| `مكتبة_ستوراج_لوكال_لوكال_ستوراج_اقرأ` | `terria_catalog.storage.local.LocalStorage.read` | دالة |
| `مكتبة_ستوراج_لوكال_لوكال_ستوراج_اقرأ_دوكومينت` | `terria_catalog.storage.local.LocalStorage.read_document` | دالة |
| `مكتبة_ستوراج_لوكال_لوكال_ستوراج_اكتب` | `terria_catalog.storage.local.LocalStorage.write` | دالة |
| `مكتبة_ستوراج_لوكال_لوكال_ستوراج_اكتب_دوكومينت` | `terria_catalog.storage.local.LocalStorage.write_document` | دالة |
| `مكتبة_ستوراج_لوكال_لوكال_ستوراج_يكسيستس` | `terria_catalog.storage.local.LocalStorage.exists` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير_إلى_جسون` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer.to_json` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير_ديسيرياليز_كاتالوج` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer.deserialize_catalog` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير_ديسيرياليز_ميمبير` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer.deserialize_member` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير_سيرياليز_كاتالوج` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer.serialize_catalog` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير_سيرياليز_ميمبير` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer.serialize_member` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_تيريا_جسون_سيرياليزير_فروم_جسون` | `terria_catalog.serializers.terria_json.TerriaJsonSerializer.from_json` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_ديكود_ميمبير` | `terria_catalog.serializers.terria_json.decode_member` | دالة |
| `مكتبة_سيرياليزيرس_تيريا_جسون_ينكود_ميمبير` | `terria_catalog.serializers.terria_json.encode_member` | دالة |
| `مكتبة_عناصر_اركجيس_ارك_جيس_طبّق_سيرفير_كاتالوج_عنصر` | `terria_catalog.items.arcgis.ArcGisMapServerCatalogItem` | دالة |
| `مكتبة_عناصر_اركجيس_ارك_جيس_فيتور_سيرفير_كاتالوج_عنصر` | `terria_catalog.items.arcgis.ArcGisFeatureServerCatalogItem` | دالة |
| `مكتبة_عناصر_بلاسيهولديرس_افتح_ستريت_طبّق_كاتالوج_عنصر` | `terria_catalog.items.placeholders.OpenStreetMapCatalogItem` | دالة |
| `مكتبة_عناصر_بلاسيهولديرس_جبكس_كاتالوج_عنصر` | `terria_catalog.items.placeholders.GpxCatalogItem` | دالة |
| `مكتبة_عناصر_بلاسيهولديرس_جلتف_كاتالوج_عنصر` | `terria_catalog.items.placeholders.GltfCatalogItem` | دالة |
| `مكتبة_عناصر_بلاسيهولديرس_كزمل_كاتالوج_عنصر` | `terria_catalog.items.placeholders.CzmlCatalogItem` | دالة |
| `مكتبة_عناصر_بلاسيهولديرس_كمل_كاتالوج_عنصر` | `terria_catalog.items.placeholders.KmlCatalogItem` | دالة |
| `مكتبة_عناصر_بلاسيهولديرس_مابوكس_فيكتور_تيل_كاتالوج_عنصر` | `terria_catalog.items.placeholders.MapboxVectorTileCatalogItem` | دالة |
| `مكتبة_عناصر_جيوجسون_جيو_جسون_كاتالوج_عنصر` | `terria_catalog.items.geojson.GeoJsonCatalogItem` | دالة |
| `مكتبة_عناصر_سيسيوم_3_د_تيليس_سيسيوم_3_D_تيليس_كاتالوج_عنصر` | `terria_catalog.items.cesium_3d_tiles.Cesium3DTilesCatalogItem` | دالة |
| `مكتبة_عناصر_سيسيوم_تيرين_سيسيوم_تيرين_كاتالوج_عنصر` | `terria_catalog.items.cesium_terrain.CesiumTerrainCatalogItem` | دالة |
| `مكتبة_عناصر_شابيفيل_شابيفيل_كاتالوج_عنصر` | `terria_catalog.items.shapefile.ShapefileCatalogItem` | دالة |
| `مكتبة_عناصر_كسف_كسف_كاتالوج_عنصر` | `terria_catalog.items.csv.CsvCatalogItem` | دالة |
| `مكتبة_عناصر_كوج_كوج_كاتالوج_عنصر` | `terria_catalog.items.cog.CogCatalogItem` | دالة |
| `مكتبة_عناصر_وفس_ويب_فيتور_سيرفيك_كاتالوج_عنصر` | `terria_catalog.items.wfs.WebFeatureServiceCatalogItem` | دالة |
| `مكتبة_عناصر_ومتس_ويب_طبّق_تيل_سيرفيك_كاتالوج_عنصر` | `terria_catalog.items.wmts.WebMapTileServiceCatalogItem` | دالة |
| `مكتبة_عناصر_ومس_ويب_طبّق_سيرفيك_كاتالوج_عنصر` | `terria_catalog.items.wms.WebMapServiceCatalogItem` | دالة |
| `مكتبة_عناصر_يون_يماجيري_يون_يماجيري_كاتالوج_عنصر` | `terria_catalog.items.ion_imagery.IonImageryCatalogItem` | دالة |
| `مكتبة_فاليداتورس_أساس_افتراضي_فاليداتورس` | `terria_catalog.validators.base.default_validators` | دالة |
| `مكتبة_فاليداتورس_أساس_تكرار_ميمبيرس_ويث_باثس` | `terria_catalog.validators.base.iter_members_with_paths` | دالة |
| `مكتبة_فاليداتورس_أساس_فاليدات_كاتالوج` | `terria_catalog.validators.base.validate_catalog` | دالة |
| `مكتبة_فاليداتورس_أساس_فاليداتور` | `terria_catalog.validators.base.Validator` | دالة |
| `مكتبة_فاليداتورس_أساس_فاليداتور_فاليدات` | `terria_catalog.validators.base.Validator.validate` | دالة |
| `مكتبة_فاليداتورس_ستشيما_ريكويريد_بروبيرتيس_فاليداتور` | `terria_catalog.validators.schema.RequiredPropertiesValidator` | دالة |
| `مكتبة_فاليداتورس_ستشيما_ريكويريد_بروبيرتيس_فاليداتور_فاليدات` | `terria_catalog.validators.schema.RequiredPropertiesValidator.validate` | دالة |
| `مكتبة_فاليداتورس_ستشيما_ميمبير_نوع_فاليداتور` | `terria_catalog.validators.schema.MemberTypeValidator` | دالة |
| `مكتبة_فاليداتورس_ستشيما_ميمبير_نوع_فاليداتور_فاليدات` | `terria_catalog.validators.schema.MemberTypeValidator.validate` | دالة |
| `مكتبة_فاليداتورس_هيرارتشي_دوبليكات_مسار_فاليداتور` | `terria_catalog.validators.hierarchy.DuplicatePathValidator` | دالة |
| `مكتبة_فاليداتورس_هيرارتشي_دوبليكات_مسار_فاليداتور_فاليدات` | `terria_catalog.validators.hierarchy.DuplicatePathValidator.validate` | دالة |
| `مكتبة_فاليداتورس_هيرارتشي_هيرارتشي_فاليداتور` | `terria_catalog.validators.hierarchy.HierarchyValidator` | دالة |
| `مكتبة_فاليداتورس_هيرارتشي_هيرارتشي_فاليداتور_فاليدات` | `terria_catalog.validators.hierarchy.HierarchyValidator.validate` | دالة |
| `مكتبة_فاليداتورس_يدس_دوبليكات_يد_فاليداتور` | `terria_catalog.validators.ids.DuplicateIdValidator` | دالة |
| `مكتبة_فاليداتورس_يدس_دوبليكات_يد_فاليداتور_فاليدات` | `terria_catalog.validators.ids.DuplicateIdValidator.validate` | دالة |
| `مكتبة_كاتالوج_كاتالوج` | `terria_catalog.catalog.Catalog` | دالة |
| `مكتبة_كاتالوج_كاتالوج_أضف` | `terria_catalog.catalog.Catalog.add` | دالة |
| `مكتبة_كاتالوج_كاتالوج_إلى_جسون` | `terria_catalog.catalog.Catalog.to_json` | دالة |
| `مكتبة_كاتالوج_كاتالوج_إلى_قاموس` | `terria_catalog.catalog.Catalog.to_dict` | دالة |
| `مكتبة_كاتالوج_كاتالوج_احذف` | `terria_catalog.catalog.Catalog.remove` | دالة |
| `مكتبة_كاتالوج_كاتالوج_بوبليش` | `terria_catalog.catalog.Catalog.publish` | دالة |
| `مكتبة_كاتالوج_كاتالوج_بيند_ستوراج` | `terria_catalog.catalog.Catalog.bind_storage` | دالة |
| `مكتبة_كاتالوج_كاتالوج_ترانساكتيون` | `terria_catalog.catalog.Catalog.transaction` | دالة |
| `مكتبة_كاتالوج_كاتالوج_جد` | `terria_catalog.catalog.Catalog.find` | دالة |
| `مكتبة_كاتالوج_كاتالوج_جلب` | `terria_catalog.catalog.Catalog.get` | دالة |
| `مكتبة_كاتالوج_كاتالوج_جمّع` | `terria_catalog.catalog.Catalog.group` | دالة |
| `مكتبة_كاتالوج_كاتالوج_حدّث` | `terria_catalog.catalog.Catalog.update` | دالة |
| `مكتبة_كاتالوج_كاتالوج_ريبلاك_ميمبيرس` | `terria_catalog.catalog.Catalog.replace_members` | دالة |
| `مكتبة_كاتالوج_كاتالوج_ريلود` | `terria_catalog.catalog.Catalog.reload` | دالة |
| `مكتبة_كاتالوج_كاتالوج_ريوردير` | `terria_catalog.catalog.Catalog.reorder` | دالة |
| `مكتبة_كاتالوج_كاتالوج_ساف` | `terria_catalog.catalog.Catalog.save` | دالة |
| `مكتبة_كاتالوج_كاتالوج_فاليدات` | `terria_catalog.catalog.Catalog.validate` | دالة |
| `مكتبة_كاتالوج_كاتالوج_فروم_جسون` | `terria_catalog.catalog.Catalog.from_json` | دالة |
| `مكتبة_كاتالوج_كاتالوج_فروم_س_3` | `terria_catalog.catalog.Catalog.from_s3` | دالة |
| `مكتبة_كاتالوج_كاتالوج_فروم_ستوراج` | `terria_catalog.catalog.Catalog.from_storage` | دالة |
| `مكتبة_كاتالوج_كاتالوج_فروم_ملف` | `terria_catalog.catalog.Catalog.from_file` | دالة |
| `مكتبة_كاتالوج_كاتالوج_موف` | `terria_catalog.catalog.Catalog.move` | دالة |
| `مكتبة_كاتالوج_كاتالوج_والك` | `terria_catalog.catalog.Catalog.walk` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع` | `terria_catalog.models.group.CatalogGroup` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع_أضف` | `terria_catalog.models.group.CatalogGroup.add` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع_إنشاء_جمّع` | `terria_catalog.models.group.CatalogGroup.create_group` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع_احذف` | `terria_catalog.models.group.CatalogGroup.remove` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع_جد_تشيلد` | `terria_catalog.models.group.CatalogGroup.find_child` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع_جلب_جمّع` | `terria_catalog.models.group.CatalogGroup.get_group` | دالة |
| `مكتبة_موديلس_جمّع_كاتالوج_جمّع_جمّع` | `terria_catalog.models.group.CatalogGroup.group` | دالة |
| `مكتبة_موديلس_عنصر_كاتالوج_عنصر` | `terria_catalog.models.item.CatalogItem` | دالة |
| `مكتبة_موديلس_عنصر_ورل_كاتالوج_عنصر` | `terria_catalog.models.item.UrlCatalogItem` | دالة |
| `مكتبة_موديلس_عنصر_وقت_فارينج_تريتس_ميكسين` | `terria_catalog.models.item.TimeVaryingTraitsMixin` | دالة |
| `مكتبة_موديلس_كومون_اوتلين_سيمبول` | `terria_catalog.models.common.OutlineSymbol` | دالة |
| `مكتبة_موديلس_كومون_بوليلين_جلو_ماتيريال` | `terria_catalog.models.common.PolylineGlowMaterial` | دالة |
| `مكتبة_موديلس_كومون_بوينت_سيمبول` | `terria_catalog.models.common.PointSymbol` | دالة |
| `مكتبة_موديلس_كومون_بيانات_ورل` | `terria_catalog.models.common.DataUrl` | دالة |
| `مكتبة_موديلس_كومون_بير_بروبيرتي_جيو_جسون_ستيل` | `terria_catalog.models.common.PerPropertyGeoJsonStyle` | دالة |
| `مكتبة_موديلس_كومون_بين_اوتلين_سيمبول` | `terria_catalog.models.common.BinOutlineSymbol` | دالة |
| `مكتبة_موديلس_كومون_بين_بوينت_سيمبول` | `terria_catalog.models.common.BinPointSymbol` | دالة |
| `مكتبة_موديلس_كومون_بين_تريل_سيمبول` | `terria_catalog.models.common.BinTrailSymbol` | دالة |
| `مكتبة_موديلس_كومون_بين_لابيل_سيمبول` | `terria_catalog.models.common.BinLabelSymbol` | دالة |
| `مكتبة_موديلس_كومون_تابل_اوتلين_ستيل` | `terria_catalog.models.common.TableOutlineStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_بوينت_حجم_ستيل` | `terria_catalog.models.common.TablePointSizeStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_بوينت_ستيل` | `terria_catalog.models.common.TablePointStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_تريل_ستيل` | `terria_catalog.models.common.TableTrailStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_تشارت_ستيل` | `terria_catalog.models.common.TableChartStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_تشارت_سطر_ستيل` | `terria_catalog.models.common.TableChartLineStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_ستيل` | `terria_catalog.models.common.TableStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_كولور_ستيل` | `terria_catalog.models.common.TableColorStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_كولومن` | `terria_catalog.models.common.TableColumn` | دالة |
| `مكتبة_موديلس_كومون_تابل_لابيل_ستيل` | `terria_catalog.models.common.TableLabelStyle` | دالة |
| `مكتبة_موديلس_كومون_تابل_وقت_ستيل` | `terria_catalog.models.common.TableTimeStyle` | دالة |
| `مكتبة_موديلس_كومون_تريل_سيمبول` | `terria_catalog.models.common.TrailSymbol` | دالة |
| `مكتبة_موديلس_كومون_جيو_جسون_ستيل` | `terria_catalog.models.common.GeoJsonStyle` | دالة |
| `مكتبة_موديلس_كومون_ريكتانجل` | `terria_catalog.models.common.Rectangle` | دالة |
| `مكتبة_موديلس_كومون_ريكتانجل_فروم_باوندس` | `terria_catalog.models.common.Rectangle.from_bounds` | دالة |
| `مكتبة_موديلس_كومون_سكال_حسب_ديستانك` | `terria_catalog.models.common.ScaleByDistance` | دالة |
| `مكتبة_موديلس_كومون_سوليد_كولور_ماتيريال` | `terria_catalog.models.common.SolidColorMaterial` | دالة |
| `مكتبة_موديلس_كومون_شورت_ريبورت_سيكتيون` | `terria_catalog.models.common.ShortReportSection` | دالة |
| `مكتبة_موديلس_كومون_فيتور_معلومات_تيمبلات` | `terria_catalog.models.common.FeatureInfoTemplate` | دالة |
| `مكتبة_موديلس_كومون_فيكتور` | `terria_catalog.models.common.Vector` | دالة |
| `مكتبة_موديلس_كومون_كاميرا` | `terria_catalog.models.common.Camera` | دالة |
| `مكتبة_موديلس_كومون_كلوستيرينج` | `terria_catalog.models.common.Clustering` | دالة |
| `مكتبة_موديلس_كومون_كولومن_ترانسفورماتيون` | `terria_catalog.models.common.ColumnTransformation` | دالة |
| `مكتبة_موديلس_كومون_لابيل_سيمبول` | `terria_catalog.models.common.LabelSymbol` | دالة |
| `مكتبة_موديلس_كومون_لات_لون_هيغت` | `terria_catalog.models.common.LatLonHeight` | دالة |
| `مكتبة_موديلس_كومون_لوك_عند` | `terria_catalog.models.common.LookAt` | دالة |
| `مكتبة_موديلس_كومون_ليجيند` | `terria_catalog.models.common.Legend` | دالة |
| `مكتبة_موديلس_كومون_ليجيند_عنصر` | `terria_catalog.models.common.LegendItem` | دالة |
| `مكتبة_موديلس_كومون_معلومات_سيكتيون` | `terria_catalog.models.common.InfoSection` | دالة |
| `مكتبة_موديلس_كومون_ميتاداتا_ورل` | `terria_catalog.models.common.MetadataUrl` | دالة |
| `مكتبة_موديلس_كومون_يديل_زوم` | `terria_catalog.models.common.IdealZoom` | دالة |
| `مكتبة_موديلس_كومون_ينوم_اوتلين_سيمبول` | `terria_catalog.models.common.EnumOutlineSymbol` | دالة |
| `مكتبة_موديلس_كومون_ينوم_بوينت_سيمبول` | `terria_catalog.models.common.EnumPointSymbol` | دالة |
| `مكتبة_موديلس_كومون_ينوم_تريل_سيمبول` | `terria_catalog.models.common.EnumTrailSymbol` | دالة |
| `مكتبة_موديلس_كومون_ينوم_ديمينسيون` | `terria_catalog.models.common.EnumDimension` | دالة |
| `مكتبة_موديلس_كومون_ينوم_ديمينسيون_خيار` | `terria_catalog.models.common.EnumDimensionOption` | دالة |
| `مكتبة_موديلس_كومون_ينوم_كولور` | `terria_catalog.models.common.EnumColor` | دالة |
| `مكتبة_موديلس_كومون_ينوم_لابيل_سيمبول` | `terria_catalog.models.common.EnumLabelSymbol` | دالة |
| `مكتبة_موديلس_كومون_ينيتيال_ميساج` | `terria_catalog.models.common.InitialMessage` | دالة |
| `مكتبة_موديلس_ميمبير_جينيريك_كاتالوج_ميمبير` | `terria_catalog.models.member.GenericCatalogMember` | دالة |
| `مكتبة_موديلس_ميمبير_كاتالوج_ميمبير` | `terria_catalog.models.member.CatalogMember` | دالة |
| `مكتبة_موديلس_ميمبير_كاتالوج_ميمبير_ويث` | `terria_catalog.models.member.CatalogMember.with_` | دالة |
| `مكتبة_موديلس_ميمبير_ميمبير_كونتينير` | `terria_catalog.models.member.MemberContainer` | دالة |
| `مكتبة_وبيراتيونس_أضف_أضف_ميمبير` | `terria_catalog.operations.add.add_member` | دالة |
| `مكتبة_وبيراتيونس_احذف_احذف_ميمبير` | `terria_catalog.operations.remove.remove_member` | دالة |
| `مكتبة_وبيراتيونس_حدّث_حدّث_ميمبير` | `terria_catalog.operations.update.update_member` | دالة |
| `مكتبة_وبيراتيونس_ريوردير_ريوردير_ميمبيرس` | `terria_catalog.operations.reorder.reorder_members` | دالة |
| `مكتبة_وبيراتيونس_موف_موف_ميمبير` | `terria_catalog.operations.move.move_member` | دالة |
| `مكتبة_وتيلس_باثس_اربط_مسار` | `terria_catalog.utils.paths.join_path` | دالة |
| `مكتبة_وتيلس_باثس_بارينت_مسار` | `terria_catalog.utils.paths.parent_path` | دالة |
| `مكتبة_وتيلس_باثس_قسّم_مسار` | `terria_catalog.utils.paths.split_path` | دالة |
| `مكتبة_وتيلس_باثس_نورماليز_مسار` | `terria_catalog.utils.paths.normalize_path` | دالة |
| `مكتبة_وتيلس_نامينج_سناك_إلى_كاميل` | `terria_catalog.utils.naming.snake_to_camel` | دالة |
| `مكتبة_وتيلس_نامينج_كاميل_إلى_سناك` | `terria_catalog.utils.naming.camel_to_snake` | دالة |
| `مكتبة_يكسيبتيونس_تيريا_كاتالوج_خطأ` | `terria_catalog.exceptions.TerriaCatalogError` | دالة |
| `مكتبة_يكسيبتيونس_دوبليكات_ميمبير_خطأ` | `terria_catalog.exceptions.DuplicateMemberError` | دالة |
| `مكتبة_يكسيبتيونس_ستوراج_خطأ` | `terria_catalog.exceptions.StorageError` | دالة |
| `مكتبة_يكسيبتيونس_سيرياليزاتيون_خطأ` | `terria_catalog.exceptions.SerializationError` | دالة |
| `مكتبة_يكسيبتيونس_فاليداتيون_خطأ` | `terria_catalog.exceptions.ValidationError` | دالة |
| `مكتبة_يكسيبتيونس_فاليداتيون_فيليد_خطأ` | `terria_catalog.exceptions.ValidationFailedError` | دالة |
| `مكتبة_يكسيبتيونس_كاتالوج_خطأ` | `terria_catalog.exceptions.CatalogError` | دالة |
| `مكتبة_يكسيبتيونس_كونديتيونال_اكتب_خطأ` | `terria_catalog.exceptions.ConditionalWriteError` | دالة |
| `مكتبة_يكسيبتيونس_مسار_نوت_فاوند_خطأ` | `terria_catalog.exceptions.PathNotFoundError` | دالة |
| `مكتبة_يكسيبتيونس_ميمبير_نوت_فاوند_خطأ` | `terria_catalog.exceptions.MemberNotFoundError` | دالة |
| `مكتبة_يكسيبتيونس_نوت_A_جمّع_خطأ` | `terria_catalog.exceptions.NotAGroupError` | دالة |
| `مكتبة_يكسيبتيونس_ونسوبورتيد_ستوراج_وبيراتيون` | `terria_catalog.exceptions.UnsupportedStorageOperation` | دالة |
| `مكتبة_اجينت_تولس_SPEC` | `terria_catalog.agent.tools._SPEC` | ثابت |
| `مكتبة_اجينت_تولس_يدينتيفير` | `terria_catalog.agent.tools._IDENTIFIER` | ثابت |
| `مكتبة_اجينت_مكب_سيرفير_TYPE_تشيكينج` | `terria_catalog.agent.mcp_server.TYPE_CHECKING` | ثابت |
| `مكتبة_اجينت_مكب_سيرفير_سيرفير_NAME` | `terria_catalog.agent.mcp_server.SERVER_NAME` | ثابت |
| `مكتبة_ترانساكتيون_TYPE_تشيكينج` | `terria_catalog.transaction.TYPE_CHECKING` | ثابت |
| `مكتبة_ريجيستري_TYPE_تشيكينج` | `terria_catalog.registry.TYPE_CHECKING` | ثابت |
| `مكتبة_ريجيستري_ريجيستري` | `terria_catalog.registry._REGISTRY` | ثابت |
| `مكتبة_ريليس_TYPE_تشيكينج` | `terria_catalog.release.TYPE_CHECKING` | ثابت |
| `مكتبة_ستوراج_س_3_TYPE_تشيكينج` | `terria_catalog.storage.s3.TYPE_CHECKING` | ثابت |
| `مكتبة_سيرياليزيرس_تيريا_جسون_TYPE_HINT_CACHE` | `terria_catalog.serializers.terria_json._TYPE_HINT_CACHE` | ثابت |
| `مكتبة_سيرياليزيرس_تيريا_جسون_TYPE_تشيكينج` | `terria_catalog.serializers.terria_json.TYPE_CHECKING` | ثابت |
| `مكتبة_سيرياليزيرس_تيريا_جسون_اعكس_KEY_CACHE` | `terria_catalog.serializers.terria_json._REVERSE_KEY_CACHE` | ثابت |
| `مكتبة_كاتالوج_TYPE_تشيكينج` | `terria_catalog.catalog.TYPE_CHECKING` | ثابت |
| `مكتبة_وتيلس_باثس_افتراضي_سيباراتور` | `terria_catalog.utils.paths.DEFAULT_SEPARATOR` | ثابت |
