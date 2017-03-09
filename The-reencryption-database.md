create sequence file_id_seq;
create table file(
   file_id int primary key not null default nextval('file_id_seq'),
   path text,
   dest-path text, 
   stable_id text,
);

create sequence process_id_seq;
create table process(
 process_id int primary key not null default nextval('process_id_seq'),
 description text,
);

create sequence status_id_seq
create process_status_cv(
  status_id int primary key not null default nextval('status_id_seq'),
  process_id int reference process(process_id),
  description text,
);

create sequence result_id_seq
create process_result_cv(
 result_id int primary key not null default nextval(result_id_seq),
 process_id int reference process(process_id),
 description text,
);

create sequence status1_id_seq
create process_status(
 process_status_id int primary key not null default nextval(status1_id_seq),
 file_id int reference file(file_id),
 status_id int reference process_status_cv(status_id),
 result_id int reference process_result_cv(result_id),
);

create sequence log_id_seq
create process_log(
 process_log_id int primary key not null default nextval(log_id_seq),
 process_id int reference process(process_id),
 status_id int reference status(status_id),
 time_updated date,
);