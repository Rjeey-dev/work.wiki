select  fipoint_member_id as  point_member_id,fiabonent_id abonent_id
from sw.point_members m
left join sw.auth.abonents ab on  ab.fiabonent_id = m.fiabonent_id on name=fsabonent_name
left join sw.point_fwd_targets t on t.fipoint_fwd_target_id = m.fipoint_member_id and t.fifwd_target_type = m.fifwd_target_type
WHERE m.fipoint_id = ? AND a.fiactive = ? AND a.fiis_system = ? AND point_member_id 
limit 3