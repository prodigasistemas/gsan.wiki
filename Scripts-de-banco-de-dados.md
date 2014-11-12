### Verificar processos ativos

`
select pid, usename as Usuario, client_addr as IP, 
datname as Base, substr(query_start,1,30) as DataInicio, 
substr(now()-query_start,1,8) as "tempo rodando", 
query as Comando
from   pg_stat_activity
where  datname = 'comercial' --- and
      ---- state <> '<IDLE>'
order by datname, query_start, pid;
`