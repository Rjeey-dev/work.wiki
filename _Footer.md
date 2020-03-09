 select ab.fiabonent_id as abonent_id, ab.fiabonent_type as number_type, 
aa.fiapp_profile_id as profile_id, aa.fsnumber as number from auth.abonents ab join sw.app_activation aa
ON aa.fsaccount_code = RPAD(ab.fiabonent_id::varchar, 32)
WHERE aa.finumber_target = 0 AND ab.fiproduct_id = 300012869 AND ab.fiactive = 1
select c.fipoint_fwd_schema_id as schema_id, c.fipoint_ctx_setting_id as profile_id, fsschema_name as schema_name
from sw.point_ctx_settings c  
join sw.point_fwd_schemas f on c.fipoint_fwd_schema_id = f.fipoint_fwd_schema_id 
WHERE c.fipoint_fwd_schema_id IS NOT NULL AND f.fishow_at_web <> 2 AND c.fipoint_id =