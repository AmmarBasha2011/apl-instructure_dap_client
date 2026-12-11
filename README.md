# مكتبة instructure_dap_client للغة APL

مكتبة dap للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dap`.

## التثبيت

```
عمار مكتبة تحميل instructure_dap_client
```

أو من داخل مشروعك:

```apl
استورد dap
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dap`، فلازم تكون متسطبة:

```
pip install instructure-dap-client
```

## الكلمات اللي بتضيفها

**255 عنصراً عربياً** (الدوال: 226، الثوابت: 29).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `داب_إعادة_محاولة_خيارات_كوستوم_أسّي_إعادة_محاولة` | `dap.retry_options.CustomExponentialRetry` | دالة |
| `داب_إعادة_محاولة_خيارات_كوستوم_أسّي_إعادة_محاولة_جلب_مهلة` | `dap.retry_options.CustomExponentialRetry.get_timeout` | دالة |
| `داب_ابي_DAP_سيسيون` | `dap.api.DAPSession` | دالة |
| `داب_ابي_DAP_سيسيون_أغلق` | `dap.api.DAPSession.close` | دالة |
| `داب_ابي_DAP_سيسيون_انتظار_ثوانٍ` | `dap.api.DAPSession.wait_seconds` | دالة |
| `داب_ابي_DAP_سيسيون_اوثينتيكات` | `dap.api.DAPSession.authenticate` | دالة |
| `داب_ابي_DAP_سيسيون_اويت_جوب` | `dap.api.DAPSession.await_job` | دالة |
| `داب_ابي_DAP_سيسيون_تدفق_ريساورك` | `dap.api.DAPSession.stream_resource` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_تابل_بيانات` | `dap.api.DAPSession.get_table_data` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_تابل_ستشيما` | `dap.api.DAPSession.get_table_schema` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_تابل_قائمة` | `dap.api.DAPSession.get_table_list` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_تابليس` | `dap.api.DAPSession.get_tables` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_جوب` | `dap.api.DAPSession.get_job` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_جوب_ستاتوس` | `dap.api.DAPSession.get_job_status` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_ريساورسيس` | `dap.api.DAPSession.get_resources` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_ناميسباسيس` | `dap.api.DAPSession.get_namespaces` | دالة |
| `داب_ابي_DAP_سيسيون_جلب_وبجيكتس` | `dap.api.DAPSession.get_objects` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_تابل_بيانات` | `dap.api.DAPSession.download_table_data` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_تابل_ستشيما` | `dap.api.DAPSession.download_table_schema` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_تابليس_بيانات` | `dap.api.DAPSession.download_tables_data` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_تابليس_ستشيما` | `dap.api.DAPSession.download_tables_schema` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_ريساورسيس` | `dap.api.DAPSession.download_resources` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_ريساورك` | `dap.api.DAPSession.download_resource` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_وبجيكت` | `dap.api.DAPSession.download_object` | دالة |
| `داب_ابي_DAP_سيسيون_دونلود_وبجيكتس` | `dap.api.DAPSession.download_objects` | دالة |
| `داب_ابي_DAP_سيسيون_كويري_سنابشوت` | `dap.api.DAPSession.query_snapshot` | دالة |
| `داب_ابي_DAP_سيسيون_كويري_ينكريمينتال` | `dap.api.DAPSession.query_incremental` | دالة |
| `داب_ابي_DAP_سيسيون_يكسيكوت_جوب` | `dap.api.DAPSession.execute_job` | دالة |
| `داب_ابي_DAP_سيسيون_يكسيكوت_وبيراتيون_عند_تابليس` | `dap.api.DAPSession.execute_operation_on_tables` | دالة |
| `داب_ابي_DAP_كلينت` | `dap.api.DAPClient` | دالة |
| `داب_اكتيونس_أسقط_دب_أسقط_دب` | `dap.actions.drop_db.drop_db` | دالة |
| `داب_اكتيونس_تزامن_دب_تزامن_دب` | `dap.actions.sync_db.sync_db` | دالة |
| `داب_اكتيونس_دونلود_ستشيما_دونلود_ستشيما` | `dap.actions.download_schema.download_schema` | دالة |
| `داب_اكتيونس_دونلود_سنابشوت_دونلود_سنابشوت` | `dap.actions.download_snapshot.download_snapshot` | دالة |
| `داب_اكتيونس_دونلود_ينكريمينتال_دونلود_ينكريمينتال` | `dap.actions.download_incremental.download_incremental` | دالة |
| `داب_اكتيونس_قائمة_تابليس_قائمة_تابليس` | `dap.actions.list_tables.list_tables` | دالة |
| `داب_اكتيونس_قائمة_دب_سيل` | `dap.actions.list_db.cell` | دالة |
| `داب_اكتيونس_قائمة_دب_قائمة_دب` | `dap.actions.list_db.list_db` | دالة |
| `داب_اكتيونس_قائمة_دب_كالكولات_اج` | `dap.actions.list_db.calculate_age` | دالة |
| `داب_اكتيونس_قائمة_ناميسباسيس_قائمة_ناميسباسيس` | `dap.actions.list_namespaces.list_namespaces` | دالة |
| `داب_اكتيونس_ينيت_دب_ينيت_دب` | `dap.actions.init_db.init_db` | دالة |
| `داب_اوث_اكسيس_توكين` | `dap.auth.AccessToken` | دالة |
| `داب_اوث_اكسيس_توكين_هل_يكسبيرينج` | `dap.auth.AccessToken.is_expiring` | دالة |
| `داب_اوث_اوثينتيكاتور` | `dap.auth.Authenticator` | دالة |
| `داب_اوث_اوثينتيكاتور_اوثينتيكات` | `dap.auth.Authenticator.authenticate` | دالة |
| `داب_اوث_تابل_اكسيس` | `dap.auth.TableAccess` | دالة |
| `داب_تراكينج_تراكينج_بيانات` | `dap.tracking.TrackingData` | دالة |
| `داب_تراكينج_تراكينج_بيانات_ضبط_كمد_معلومات` | `dap.tracking.TrackingData.set_cmd_info` | دالة |
| `داب_تراكينج_ريدوك_إلى_فاليد_حجم` | `dap.tracking.reduce_to_valid_size` | دالة |
| `داب_تراكينج_سيند_تراكينج_بيانات` | `dap.tracking.send_tracking_data` | دالة |
| `داب_تراكينج_يكسيكوتينج_ين_كلي_نمط` | `dap.tracking.executing_in_cli_mode` | دالة |
| `داب_ترانسبورت_ترانسبورت` | `dap.transport.Transport` | دالة |
| `داب_ترانسبورت_ترانسبورت_بوست` | `dap.transport.Transport.post` | دالة |
| `داب_ترانسبورت_ترانسبورت_جلب` | `dap.transport.Transport.get` | دالة |
| `داب_تشانيل_افتراضي_هيديرس` | `dap.channel.default_headers` | دالة |
| `داب_تشانيل_داب_ابي_تشانيل` | `dap.channel.DapApiChannel` | دالة |
| `داب_تشانيل_داب_ابي_تشانيل_أغلق` | `dap.channel.DapApiChannel.close` | دالة |
| `داب_تشانيل_داب_ابي_تشانيل_اوثينتيكات` | `dap.channel.DapApiChannel.authenticate` | دالة |
| `داب_تشانيل_داب_ابي_تشانيل_بوست` | `dap.channel.DapApiChannel.post` | دالة |
| `داب_تشانيل_داب_ابي_تشانيل_جلب` | `dap.channel.DapApiChannel.get` | دالة |
| `داب_تشانيل_دونلود_تشانيل` | `dap.channel.DownloadChannel` | دالة |
| `داب_تشانيل_دونلود_تشانيل_أغلق` | `dap.channel.DownloadChannel.close` | دالة |
| `داب_تشانيل_دونلود_تشانيل_جلب` | `dap.channel.DownloadChannel.get` | دالة |
| `داب_تيميستامب_فاليد_نيف_تاريخ_ووقت` | `dap.timestamp.valid_naive_datetime` | دالة |
| `داب_تيميستامب_فاليد_وتك_تاريخ_ووقت` | `dap.timestamp.valid_utc_datetime` | دالة |
| `داب_تيميستامب_قيّد_نيف_تاريخ_ووقت` | `dap.timestamp.clamp_naive_datetime` | دالة |
| `داب_داب_أنواع_URL` | `dap.dap_types.URL` | دالة |
| `داب_داب_أنواع_URL_إلى_جسون` | `dap.dap_types.URL.to_json` | دالة |
| `داب_داب_أنواع_URL_فروم_جسون` | `dap.dap_types.URL.from_json` | دالة |
| `داب_داب_أنواع_تابل_بيانات_نتيجة` | `dap.dap_types.TableDataResult` | دالة |
| `داب_داب_أنواع_تابل_جوب` | `dap.dap_types.TableJob` | دالة |
| `داب_داب_أنواع_تابل_جوب_جسون` | `dap.dap_types.TableJob.json` | دالة |
| `داب_داب_أنواع_تابل_قائمة` | `dap.dap_types.TableList` | دالة |
| `داب_داب_أنواع_تابل_كويري` | `dap.dap_types.TableQuery` | دالة |
| `داب_داب_أنواع_توكين_بروبيرتيس` | `dap.dap_types.TokenProperties` | دالة |
| `داب_داب_أنواع_جلب_تابل_بيانات_نتيجة` | `dap.dap_types.GetTableDataResult` | دالة |
| `داب_داب_أنواع_جوب_ستاتوس` | `dap.dap_types.JobStatus` | دالة |
| `داب_داب_أنواع_جوب_ستاتوس_هل_تيرمينال` | `dap.dap_types.JobStatus.isTerminal` | دالة |
| `داب_داب_أنواع_دونلود_تابل_بيانات_نتيجة` | `dap.dap_types.DownloadTableDataResult` | دالة |
| `داب_داب_أنواع_ريساورك` | `dap.dap_types.Resource` | دالة |
| `داب_داب_أنواع_ريساورك_نتيجة` | `dap.dap_types.ResourceResult` | دالة |
| `داب_داب_أنواع_سنابشوت_كويري` | `dap.dap_types.SnapshotQuery` | دالة |
| `داب_داب_أنواع_فورمات` | `dap.dap_types.Format` | دالة |
| `داب_داب_أنواع_فيرسيونيد_ستشيما` | `dap.dap_types.VersionedSchema` | دالة |
| `داب_داب_أنواع_فيليد_جوب` | `dap.dap_types.FailedJob` | دالة |
| `داب_داب_أنواع_كريدينتيالس` | `dap.dap_types.Credentials` | دالة |
| `داب_داب_أنواع_كريدينتيالس_إنشاء` | `dap.dap_types.Credentials.create` | دالة |
| `داب_داب_أنواع_كومبليت_جوب` | `dap.dap_types.CompleteJob` | دالة |
| `داب_داب_أنواع_كومبليت_سنابشوت_جوب` | `dap.dap_types.CompleteSnapshotJob` | دالة |
| `داب_داب_أنواع_كومبليت_ينكريمينتال_جوب` | `dap.dap_types.CompleteIncrementalJob` | دالة |
| `داب_داب_أنواع_ناميسباك_قائمة` | `dap.dap_types.NamespaceList` | دالة |
| `داب_داب_أنواع_نمط` | `dap.dap_types.Mode` | دالة |
| `داب_داب_أنواع_وبجيكت` | `dap.dap_types.Object` | دالة |
| `داب_داب_أنواع_ينكريمينتال_كويري` | `dap.dap_types.IncrementalQuery` | دالة |
| `داب_داب_خطأ_DAP_كلينت_خطأ` | `dap.dap_error.DAPClientError` | دالة |
| `داب_داب_خطأ_O_اوث_توكين_خطأ` | `dap.dap_error.OAuthTokenError` | دالة |
| `داب_داب_خطأ_O_اوث_توكين_خطأ_ديسكريب` | `dap.dap_error.OAuthTokenError.describe` | دالة |
| `داب_داب_خطأ_اكاونت_ديسابليد_خطأ` | `dap.dap_error.AccountDisabledError` | دالة |
| `داب_داب_خطأ_اكاونت_نوت_ونبورديد_خطأ` | `dap.dap_error.AccountNotOnboardedError` | دالة |
| `داب_داب_خطأ_اكاونت_وندير_مينتينانك_خطأ` | `dap.dap_error.AccountUnderMaintenanceError` | دالة |
| `داب_داب_خطأ_اوت_من_مدى_خطأ` | `dap.dap_error.OutOfRangeError` | دالة |
| `داب_داب_خطأ_اوثوريزاتيون_فيليد_خطأ` | `dap.dap_error.AuthorizationFailedError` | دالة |
| `داب_داب_خطأ_اوثينتيكاتيون_خطأ` | `dap.dap_error.AuthenticationError` | دالة |
| `داب_داب_خطأ_بروسيسينج_خطأ` | `dap.dap_error.ProcessingError` | دالة |
| `داب_داب_خطأ_تابل_اكسيس_نوت_جرانتيد_خطأ` | `dap.dap_error.TableAccessNotGrantedError` | دالة |
| `داب_داب_خطأ_جاتيوي_مهلة_خطأ` | `dap.dap_error.GatewayTimeoutError` | دالة |
| `داب_داب_خطأ_دونلود_خطأ` | `dap.dap_error.DownloadError` | دالة |
| `داب_داب_خطأ_ريكويست_نوع_فوربيدين_خطأ` | `dap.dap_error.RequestTypeForbiddenError` | دالة |
| `داب_داب_خطأ_سنابشوت_ريكويريد_خطأ` | `dap.dap_error.SnapshotRequiredError` | دالة |
| `داب_داب_خطأ_سيرفير_خطأ` | `dap.dap_error.ServerError` | دالة |
| `داب_داب_خطأ_فاليداتيون_خطأ` | `dap.dap_error.ValidationError` | دالة |
| `داب_داب_خطأ_لوكاتيون` | `dap.dap_error.Location` | دالة |
| `داب_داب_خطأ_نوت_فاوند_خطأ` | `dap.dap_error.NotFoundError` | دالة |
| `داب_داب_خطأ_وبيراتيون_خطأ` | `dap.dap_error.OperationError` | دالة |
| `داب_ريبليكاتور_ريكورد_فاليداتيون_جد_عشري_فيلد_ينديسيس` | `dap.replicator.record_validation.find_float_field_indices` | دالة |
| `داب_ريبليكاتور_ريكورد_فاليداتيون_جد_نون_فينيت_فيلد` | `dap.replicator.record_validation.find_non_finite_field` | دالة |
| `داب_ريبليكاتور_ريكورد_فاليداتيون_ريجيكتس_نون_فينيت` | `dap.replicator.record_validation.rejects_non_finite` | دالة |
| `داب_ريبليكاتور_ريكورد_فاليداتيون_فاليدات_ريكوردس` | `dap.replicator.record_validation.validate_records` | دالة |
| `داب_ريبليكاتور_ريكورد_فاليداتيون_فاليداتيد_ريكوردس` | `dap.replicator.record_validation.validated_records` | دالة |
| `داب_ريبليكاتور_سقل_SQL_أسقط` | `dap.replicator.sql.SQLDrop` | دالة |
| `داب_ريبليكاتور_سقل_SQL_أسقط_أسقط` | `dap.replicator.sql.SQLDrop.drop` | دالة |
| `داب_ريبليكاتور_سقل_SQL_ريبليكاتور` | `dap.replicator.sql.SQLReplicator` | دالة |
| `داب_ريبليكاتور_سقل_SQL_ريبليكاتور_سينتشرونيز` | `dap.replicator.sql.SQLReplicator.synchronize` | دالة |
| `داب_ريبليكاتور_سقل_SQL_ريبليكاتور_فيرسيون_وبجراد` | `dap.replicator.sql.SQLReplicator.version_upgrade` | دالة |
| `داب_ريبليكاتور_سقل_SQL_ريبليكاتور_ينيتياليز` | `dap.replicator.sql.SQLReplicator.initialize` | دالة |
| `داب_ريبليكاتور_سقل_ميتاتابل_هاندلير_أسقط_احذف_تابل_ميتاداتا` | `dap.replicator.sql_metatable_handler.drop_delete_table_metadata` | دالة |
| `داب_ريبليكاتور_سقل_ميتاتابل_هاندلير_تزامن_وبسيرت_تابل_ميتاداتا` | `dap.replicator.sql_metatable_handler.sync_upsert_table_metadata` | دالة |
| `داب_ريبليكاتور_سقل_ميتاتابل_هاندلير_جلب_تابل_ميتا_ريكورد` | `dap.replicator.sql_metatable_handler.get_table_meta_record` | دالة |
| `داب_ريبليكاتور_سقل_ميتاتابل_هاندلير_جلب_تابل_ناميس_ين_ناميسباك_فروم_ميتا` | `dap.replicator.sql_metatable_handler.get_table_names_in_namespace_from_meta` | دالة |
| `داب_ريبليكاتور_سقل_ميتاتابل_هاندلير_ينيتدب_أدرج_تابل_ميتاداتا` | `dap.replicator.sql_metatable_handler.initdb_insert_table_metadata` | دالة |
| `داب_ريبليكاتور_سقل_وب_أسقط_سقل_وب_أسقط` | `dap.replicator.sql_op_drop.SqlOpDrop` | دالة |
| `داب_ريبليكاتور_سقل_وب_أسقط_سقل_وب_أسقط_شغّل` | `dap.replicator.sql_op_drop.SqlOpDrop.run` | دالة |
| `داب_ريبليكاتور_سقل_وب_إنشاء_تابل_داتاكلاس` | `dap.replicator.sql_op.create_table_dataclass` | دالة |
| `داب_ريبليكاتور_سقل_وب_اسينك_كاونتينج_مكرر` | `dap.replicator.sql_op.AsyncCountingIterator` | دالة |
| `داب_ريبليكاتور_سقل_وب_تزامن_سقل_وب_تزامن` | `dap.replicator.sql_op_sync.SqlOpSync` | دالة |
| `داب_ريبليكاتور_سقل_وب_تزامن_سقل_وب_تزامن_تزامن_أدرج_بيانات_فروم_فيليس_إلى_دب` | `dap.replicator.sql_op_sync.SqlOpSync.sync_insert_data_from_files_to_db` | دالة |
| `داب_ريبليكاتور_سقل_وب_تزامن_سقل_وب_تزامن_شغّل` | `dap.replicator.sql_op_sync.SqlOpSync.run` | دالة |
| `داب_ريبليكاتور_سقل_وب_تزامن_سقل_وب_تزامن_وبسيرت_روس` | `dap.replicator.sql_op_sync.SqlOpSync.upsert_rows` | دالة |
| `داب_ريبليكاتور_سقل_وب_جلب_مودول_فور_ناميسباك` | `dap.replicator.sql_op.get_module_for_namespace` | دالة |
| `داب_ريبليكاتور_سقل_وب_سقل_وب` | `dap.replicator.sql_op.SqlOp` | دالة |
| `داب_ريبليكاتور_سقل_وب_سقل_وب_جلب_تابولار_مابينج` | `dap.replicator.sql_op.SqlOp.get_tabular_mapping` | دالة |
| `داب_ريبليكاتور_سقل_وب_سقل_وب_شغّل` | `dap.replicator.sql_op.SqlOp.run` | دالة |
| `داب_ريبليكاتور_سقل_وب_فيتش_ستشيما_فور_تابل` | `dap.replicator.sql_op.fetch_schema_for_table` | دالة |
| `داب_ريبليكاتور_سقل_وب_ينيت_سقل_وب_ينيت` | `dap.replicator.sql_op_init.SqlOpInit` | دالة |
| `داب_ريبليكاتور_سقل_وب_ينيت_سقل_وب_ينيت_شغّل` | `dap.replicator.sql_op_init.SqlOpInit.run` | دالة |
| `داب_ريبليكاتور_سقل_وب_ينيت_سقل_وب_ينيت_ينيت_أدرج_بيانات_فروم_فيليس_إلى_دب` | `dap.replicator.sql_op_init.SqlOpInit.init_insert_data_from_files_to_db` | دالة |
| `داب_ريبليكاتور_ميتا_ستشيما_تابل_تزامن` | `dap.replicator.meta_schema.table_sync` | دالة |
| `داب_ريبليكاتور_ميتا_ستشيما_داتاباس_فيرسيون` | `dap.replicator.meta_schema.database_version` | دالة |
| `داب_سجل_إنشاء_داب_لوجير_فاكتوري` | `dap.log.create_dap_logger_factory` | دالة |
| `داب_سجل_إنشاء_سجل_فورماتير` | `dap.log.create_log_formatter` | دالة |
| `داب_سجل_جسون_فورماتير` | `dap.log.JsonFormatter` | دالة |
| `داب_سجل_جسون_فورماتير_فورمات` | `dap.log.JsonFormatter.format` | دالة |
| `داب_سجل_سجل_سيستيم_معلومات` | `dap.log.log_system_info` | دالة |
| `داب_سجل_سيتوب_تسجيل` | `dap.log.setup_logging` | دالة |
| `داب_سجل_ضبط_تابل` | `dap.log.set_table` | دالة |
| `داب_سجل_ضبط_ناميسباك` | `dap.log.set_namespace` | دالة |
| `داب_سجل_كونفيجور_تسجيل` | `dap.log.configure_logging` | دالة |
| `داب_سجل_ليفيل_فورماتير` | `dap.log.LevelFormatter` | دالة |
| `داب_سجل_ليفيل_فورماتير_فورمات` | `dap.log.LevelFormatter.format` | دالة |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_فيرسيون_وبجرادير` | `dap.version_upgrade.db_version_upgrader.VersionUpgrader` | دالة |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_فيرسيون_وبجرادير_وبجراد` | `dap.version_upgrade.db_version_upgrader.VersionUpgrader.upgrade` | دالة |
| `داب_كوماندس_جلوبال_خيارات_اقرأ_داب_تراكينج_ينف_فار` | `dap.commands.global_options.read_dap_tracking_env_var` | دالة |
| `داب_كوماندس_جلوبال_خيارات_جلوبال_خيارات` | `dap.commands.global_options.GlobalOptions` | دالة |
| `داب_كوماندس_جلوبال_خيارات_داب_تراكينج_فاليد_قيم` | `dap.commands.global_options.dap_tracking_valid_values` | دالة |
| `داب_كوماندس_كوماند_جمّع_كوستوم_جمّع` | `dap.commands.command_group.CustomGroup` | دالة |
| `داب_كوماندس_كوماند_جمّع_كوستوم_جمّع_فورمات_هيلب` | `dap.commands.command_group.CustomGroup.format_help` | دالة |
| `داب_كوماندس_كوماند_جمّع_كوستوم_جمّع_قائمة_كوماندس` | `dap.commands.command_group.CustomGroup.list_commands` | دالة |
| `داب_كوماندس_كوماندس_الياس_جمّع` | `dap.commands.commands.AliasGroup` | دالة |
| `داب_كوماندس_كوماندس_الياس_جمّع_جلب_كوماند` | `dap.commands.commands.AliasGroup.get_command` | دالة |
| `داب_كوماندس_كوماندس_اوتبوت_دير_خيار` | `dap.commands.commands.output_dir_option` | دالة |
| `داب_كوماندس_كوماندس_تابل_خيار` | `dap.commands.commands.table_option` | دالة |
| `داب_كوماندس_كوماندس_تابل_خيار_رد_نداء` | `dap.commands.commands.table_option_callback` | دالة |
| `داب_كوماندس_كوماندس_داب_كوماند` | `dap.commands.commands.dap_command` | دالة |
| `داب_كوماندس_كوماندس_سينك_خيار` | `dap.commands.commands.since_option` | دالة |
| `داب_كوماندس_كوماندس_فورمات_خيار` | `dap.commands.commands.format_option` | دالة |
| `داب_كوماندس_كوماندس_كونيكتيون_نص_خيار` | `dap.commands.commands.connection_string_option` | دالة |
| `داب_كوماندس_كوماندس_كونيكتيون_نص_خيار_رد_نداء` | `dap.commands.commands.connection_string_option_callback` | دالة |
| `داب_كوماندس_كوماندس_ناميسباك_خيار` | `dap.commands.commands.namespace_option` | دالة |
| `داب_كوماندس_كوماندس_ناميسباك_خيار_رد_نداء` | `dap.commands.commands.namespace_option_callback` | دالة |
| `داب_كوماندس_كوماندس_ونتيل_خيار` | `dap.commands.commands.until_option` | دالة |
| `داب_كوماندس_كوماندس_ينوم_نوع` | `dap.commands.commands.EnumType` | دالة |
| `داب_كوماندس_كوماندس_ينوم_نوع_كونفيرت` | `dap.commands.commands.EnumType.convert` | دالة |
| `داب_كونكورينسي_انتظار_ن` | `dap.concurrency.wait_n` | دالة |
| `داب_كونكورينسي_جاثير_ن` | `dap.concurrency.gather_n` | دالة |
| `داب_نيتوركينج_بارس_كونتينت_نتيجة` | `dap.networking.ParseContentResult` | دالة |
| `داب_نيتوركينج_بارس_كونتينت_نوع` | `dap.networking.parse_content_type` | دالة |
| `داب_نيتوركينج_جلب_كونتينت_نوع` | `dap.networking.get_content_type` | دالة |
| `داب_هتب_جسون_اقرأ_جسون_بودي` | `dap.http_json.read_json_body` | دالة |
| `داب_وي_برينت_تابل` | `dap.ui.print_table` | دالة |
| `داب_وي_برينت_ميساج` | `dap.ui.print_message` | دالة |
| `داب_وي_تابل_كولومن` | `dap.ui.TableColumn` | دالة |
| `داب_وي_تيتل` | `dap.ui.title` | دالة |
| `داب_وي_جوب_بروجريس` | `dap.ui.JobProgress` | دالة |
| `داب_وي_جوب_بروجريس_حدّث` | `dap.ui.JobProgress.update` | دالة |
| `داب_وي_خطأ` | `dap.ui.error` | دالة |
| `داب_وي_سوكسيس` | `dap.ui.success` | دالة |
| `داب_وي_ضبط_كونسول_ثيم` | `dap.ui.set_console_theme` | دالة |
| `داب_وي_ضبط_ينتيراكتيف_نمط` | `dap.ui.set_interactive_mode` | دالة |
| `داب_وي_كونسول_ثيم` | `dap.ui.ConsoleTheme` | دالة |
| `داب_وي_مسج_نوع` | `dap.ui.MsgType` | دالة |
| `داب_وي_معلومات` | `dap.ui.info` | دالة |
| `داب_وي_هل_ينتيراكتيف` | `dap.ui.is_interactive` | دالة |
| `داب_وي_وارنينج` | `dap.ui.warning` | دالة |
| `داب_ينتيجراتيون_أساس_كونيكتيون_راو_داتاباس_كونيكتيون_غلاف` | `dap.integration.base_connection.RawDatabaseConnectionWrapper` | دالة |
| `داب_ينتيجراتيون_أساس_كونيكتيون_راو_داتاباس_كونيكتيون_غلاف_قفل` | `dap.integration.base_connection.RawDatabaseConnectionWrapper.lock` | دالة |
| `داب_ينتيجراتيون_أساس_كونيكتيون_راو_داتاباس_كونيكتيون_غلاف_كوميت` | `dap.integration.base_connection.RawDatabaseConnectionWrapper.commit` | دالة |
| `داب_ينتيجراتيون_أساس_كونيكتيون_راو_داتاباس_كونيكتيون_غلاف_كوميت_يمبل` | `dap.integration.base_connection.RawDatabaseConnectionWrapper.commit_impl` | دالة |
| `داب_ينتيجراتيون_أساس_كونيكتيون_راو_داتاباس_كونيكتيون_غلاف_يكسيكوت` | `dap.integration.base_connection.RawDatabaseConnectionWrapper.execute` | دالة |
| `داب_ينتيجراتيون_داتاباس_داتاباس_كونيكتيون` | `dap.integration.database.DatabaseConnection` | دالة |
| `داب_ينتيجراتيون_داتاباس_داتاباس_كونيكتيون_إعداد` | `dap.integration.database.DatabaseConnectionConfig` | دالة |
| `داب_ينتيجراتيون_داتاباس_داتاباس_كونيكتيون_تشيك_دب_ديفاولتس` | `dap.integration.database.DatabaseConnection.check_db_defaults` | دالة |
| `داب_ينتيجراتيون_داتاباس_داتاباس_كونيكتيون_جلب_فيرسيون` | `dap.integration.database.DatabaseConnection.get_version` | دالة |
| `داب_ينتيجراتيون_داتاباس_داتاباس_كونيكتيون_فروم_إعداد` | `dap.integration.database.DatabaseConnection.from_config` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_تابل_الريدي_يكسيستس_خطأ` | `dap.integration.database_errors.TableAlreadyExistsError` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_داتاباس_بروتوكول_خطأ` | `dap.integration.database_errors.DatabaseProtocolError` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_داتاباس_خطأ` | `dap.integration.database_errors.DatabaseError` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_داتاباس_كونيكتيون_خطأ` | `dap.integration.database_errors.DatabaseConnectionError` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_ستشيما_فيرسيون_ميسماتش_خطأ` | `dap.integration.database_errors.SchemaVersionMismatchError` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_ميسينج_ميتا_اكتيون_ين_تزامن` | `dap.integration.database_errors.MissingMetaActionInSync` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_نون_فينيت_نوميريك_قيمة_خطأ` | `dap.integration.database_errors.NonFiniteNumericValueError` | دالة |
| `داب_ينتيجراتيون_داتاباس_يرورس_نون_يكسيستينج_تابل_خطأ` | `dap.integration.database_errors.NonExistingTableError` | دالة |
| `داب_ينتيجراتيون_كونيكتيون_مجرد_داتاباس_كونيكتيون` | `dap.integration.connection.AbstractDatabaseConnection` | دالة |
| `داب_ينتيجراتيون_كونيكتيون_مجرد_داتاباس_كونيكتيون_قفل` | `dap.integration.connection.AbstractDatabaseConnection.lock` | دالة |
| `داب_ينتيجراتيون_كونيكتيون_مجرد_داتاباس_كونيكتيون_كوميت` | `dap.integration.connection.AbstractDatabaseConnection.commit` | دالة |
| `داب_ينتيجراتيون_كونيكتيون_مجرد_كويري_يكسيكوتور` | `dap.integration.connection.AbstractQueryExecutor` | دالة |
| `داب_ينتيجراتيون_كونيكتيون_مجرد_كويري_يكسيكوتور_يكسيكوت` | `dap.integration.connection.AbstractQueryExecutor.execute` | دالة |
| `داب_إعادة_محاولة_خيارات_ريكويست_RETRY_COUNT` | `dap.retry_options.REQUEST_RETRY_COUNT` | ثابت |
| `داب_ابي_انتهاء_AT_VERY_CLOSE_ثوانٍ` | `dap.api.EXPIRE_AT_VERY_CLOSE_SECONDS` | ثابت |
| `داب_ابي_دونلود_كونكورينسي` | `dap.api.DOWNLOAD_CONCURRENCY` | ثابت |
| `داب_اوث_DAP_اوثوريزاتيون_ديتيلس_TYPE` | `dap.auth.DAP_AUTHORIZATION_DETAILS_TYPE` | ثابت |
| `داب_تراكينج_PENDO_EVENT_TYPE` | `dap.tracking.PENDO_EVENT_TYPE` | ثابت |
| `داب_تراكينج_PENDO_KEY_NAME` | `dap.tracking.PENDO_KEY_NAME` | ثابت |
| `داب_تراكينج_PENDO_KEY_VALUE` | `dap.tracking.PENDO_KEY_VALUE` | ثابت |
| `داب_تراكينج_PENDO_MAX_PROPS_JSON_SIZE` | `dap.tracking.PENDO_MAX_PROPS_JSON_SIZE` | ثابت |
| `داب_تراكينج_PENDO_URL` | `dap.tracking.PENDO_URL` | ثابت |
| `داب_ريبليكاتور_سقل_وب_RETRY` | `dap.replicator.sql_op.RETRY` | ثابت |
| `داب_ريبليكاتور_سقل_وب_افتراضي_دونلود_DIR` | `dap.replicator.sql_op.DEFAULT_DOWNLOAD_DIR` | ثابت |
| `داب_ريبليكاتور_سقل_وب_تزامن_META_اكتيون_NAME` | `dap.replicator.sql_op_sync.META_ACTION_NAME` | ثابت |
| `داب_ريبليكاتور_سقل_وب_تزامن_أدرج_BATCH_SIZE` | `dap.replicator.sql_op_sync.INSERT_BATCH_SIZE` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_MSSQL_دياليكت` | `dap.version_upgrade.db_version_upgrader.MSSQL_DIALECT` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_MYSQL_دياليكت` | `dap.version_upgrade.db_version_upgrader.MYSQL_DIALECT` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_SQL_أدرج_فيرسيون` | `dap.version_upgrade.db_version_upgrader.SQL_INSERT_VERSION` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_SQL_احذف_TABLE_كونتينتس` | `dap.version_upgrade.db_version_upgrader.SQL_DELETE_TABLE_CONTENTS` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_SQL_سويتش_يدينتيتي_أدرج` | `dap.version_upgrade.db_version_upgrader.SQL_SWITCH_IDENTITY_INSERT` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_بوستجريسقل_دياليكت` | `dap.version_upgrade.db_version_upgrader.POSTGRESQL_DIALECT` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_سكريبت_فيلينام_تيمبلات` | `dap.version_upgrade.db_version_upgrader.SCRIPT_FILENAME_TEMPLATE` | ثابت |
| `داب_فيرسيون_وبجراد_دب_فيرسيون_وبجرادير_لاتيست_فيرسيون` | `dap.version_upgrade.db_version_upgrader.LATEST_VERSION` | ثابت |
| `داب_وي_كونسول_ثيم_DARK` | `dap.ui.ConsoleTheme.DARK` | ثابت |
| `داب_وي_كونسول_ثيم_HIGH_كونتراست_BW` | `dap.ui.ConsoleTheme.HIGH_CONTRAST_BW` | ثابت |
| `داب_وي_كونسول_ثيم_LIGHT` | `dap.ui.ConsoleTheme.LIGHT` | ثابت |
| `داب_وي_مسج_نوع_ERROR` | `dap.ui.MsgType.ERROR` | ثابت |
| `داب_وي_مسج_نوع_INFO` | `dap.ui.MsgType.INFO` | ثابت |
| `داب_وي_مسج_نوع_TITLE` | `dap.ui.MsgType.TITLE` | ثابت |
| `داب_وي_مسج_نوع_سوكسيس` | `dap.ui.MsgType.SUCCESS` | ثابت |
| `داب_وي_مسج_نوع_وارنينج` | `dap.ui.MsgType.WARNING` | ثابت |
