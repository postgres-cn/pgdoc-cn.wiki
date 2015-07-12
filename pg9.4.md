# PostgreSQL 9.4.4 和 9.3.1的sgml变更对比

```

LANG	ADD	MOD	DEL	A&M	BLK	CMT	NBNC	STATE	BASELINE FILE	TARGET FILE
XML	2	2	0	4	0	0	4	MOD	advanced.sgml	advanced.sgml
XML	13	0	0	13	3	0	10	MOD	array.sgml	array.sgml
XML	3	0	3	3	0	0	3	MOD	auth-delay.sgml	auth-delay.sgml
XML	54	25	24	79	2	0	77	MOD	auto-explain.sgml	auto-explain.sgml
XML	40	11	9	51	3	0	48	MOD	backup.sgml	backup.sgml
XML	94	12	0	106	7	0	99	MOD	bgworker.sgml	bgworker.sgml
XML	350	55	131	405	34	0	371	MOD	catalogs.sgml	catalogs.sgml
XML	5	0	0	5	0	0	5	MOD	citext.sgml	citext.sgml
XML	94	44	190	138	4	0	134	MOD	client-auth.sgml	client-auth.sgml
XML	959	449	166	1408	63	0	1345	MOD	config.sgml	config.sgml
XML	3	4	0	7	0	0	7	MOD	contrib.sgml	contrib.sgml
XML	111	33	57	144	15	0	129	MOD	datatype.sgml	datatype.sgml
XML	5	15	0	20	0	0	20	MOD	datetime.sgml	datetime.sgml
XML	2	5	4	7	0	0	7	MOD	ddl.sgml	ddl.sgml
XML	16	21	14	37	0	0	37	MOD	dfunc.sgml	dfunc.sgml
XML	0	13	0	13	0	0	13	MOD	diskusage.sgml	diskusage.sgml
XML	1	17	8	18	0	0	18	MOD	docguide.sgml	docguide.sgml
XML	5	6	14	11	0	0	11	MOD	ecpg.sgml	ecpg.sgml
XML	0	2	0	2	0	0	2	MOD	event-trigger.sgml	event-trigger.sgml
XML	28	10	0	38	2	0	36	MOD	extend.sgml	extend.sgml
XML	4	23	0	27	0	0	27	MOD	fdwhandler.sgml	fdwhandler.sgml
XML	15	3	0	18	2	0	16	MOD	file-fdw.sgml	file-fdw.sgml
XML	11	0	0	11	1	0	10	MOD	filelist.sgml	filelist.sgml
XML	1398	219	97	1617	76	0	1541	MOD	func.sgml	func.sgml
XML	0	0	24	0	0	0	0	MOD	geqo.sgml	geqo.sgml
XML	400	8	0	408	7	0	401	MOD	gin.sgml	gin.sgml
XML	178	0	0	178	5	0	173	MOD	gist.sgml	gist.sgml
XML	86	13	0	99	2	0	97	MOD	high-availability.sgml	high-availability.sgml
XML	0	1	0	1	0	0	1	MOD	hstore.sgml	hstore.sgml
XML	0	3	0	3	0	0	3	MOD	indexam.sgml	indexam.sgml
XML	26	1	0	27	1	0	26	MOD	indices.sgml	indices.sgml
XML	10	2	0	12	1	0	11	MOD	information_schema.sgml	information_schema.sgml
XML	11	9	0	20	1	0	19	MOD	install-windows.sgml	install-windows.sgml
XML	65	42	90	107	2	0	105	MOD	installation.sgml	installation.sgml
XML	2	1	0	3	0	0	3	MOD	isn.sgml	isn.sgml
XML	540	0	0	540	47	0	493	NEW		json.sgml
XML	7	4	0	11	0	0	11	MOD	keywords.sgml	keywords.sgml
XML	34	48	10	82	3	0	79	MOD	libpq.sgml	libpq.sgml
XML	94	47	12	141	10	0	131	MOD	lobj.sgml	lobj.sgml
XML	640	0	0	640	74	0	566	NEW		logicaldecoding.sgml
XML	90	35	7	125	8	0	117	MOD	maintenance.sgml	maintenance.sgml
XML	17	2	0	19	1	0	18	MOD	manage-ag.sgml	manage-ag.sgml
XML	96	27	4	123	5	0	118	MOD	monitoring.sgml	monitoring.sgml
XML	137	31	1	168	4	0	164	MOD	mvcc.sgml	mvcc.sgml
XML	0	2	7	2	0	0	2	MOD	nls.sgml	nls.sgml
XML	22	3	21	25	0	0	25	MOD	pageinspect.sgml	pageinspect.sgml
XML	0	1	0	1	0	0	1	MOD	passwordcheck.sgml	passwordcheck.sgml
XML	24	14	1	38	3	0	35	MOD	perform.sgml	perform.sgml
XML	15	0	4	15	2	0	13	MOD	pg_xlogdump.sgml	pg_xlogdump.sgml
XML	119	6	4	125	7	0	118	MOD	pgbench.sgml	pgbench.sgml
XML	33	36	4	69	3	0	66	MOD	pgcrypto.sgml	pgcrypto.sgml
XML	3	0	3	3	0	0	3	MOD	pgfreespacemap.sgml	pgfreespacemap.sgml
XML	68	0	0	68	11	0	57	NEW		pgprewarm.sgml
XML	0	1	1	1	0	0	1	MOD	pgrowlocks.sgml	pgrowlocks.sgml
XML	76	22	5	98	4	0	94	MOD	pgstatstatements.sgml	pgstatstatements.sgml
XML	36	8	4	44	5	0	39	MOD	pgstattuple.sgml	pgstattuple.sgml
XML	11	24	7	35	1	0	34	MOD	pgupgrade.sgml	pgupgrade.sgml
XML	5	6	0	11	0	0	11	MOD	plhandler.sgml	plhandler.sgml
XML	113	94	27	207	7	0	200	MOD	plperl.sgml	plperl.sgml
XML	142	18	1	160	14	0	146	MOD	plpgsql.sgml	plpgsql.sgml
XML	15	12	1	27	1	0	26	MOD	plpython.sgml	plpython.sgml
XML	64	10	0	74	10	0	64	MOD	pltcl.sgml	pltcl.sgml
XML	62	0	0	62	10	0	52	MOD	postgres-fdw.sgml	postgres-fdw.sgml
XML	2	0	0	2	0	0	2	MOD	postgres.sgml	postgres.sgml
XML	195	18	1	213	9	0	204	MOD	protocol.sgml	protocol.sgml
XML	155	19	56	174	13	0	161	MOD	queries.sgml	queries.sgml
XML	122	25	22	147	4	0	143	MOD	recovery-config.sgml	recovery-config.sgml
XML	4	2	4	6	1	0	5	MOD	abort.sgml	abort.sgml
XML	2	0	0	2	0	0	2	MOD	allfiles.sgml	allfiles.sgml
XML	58	8	4	66	9	0	57	MOD	alter_aggregate.sgml	alter_aggregate.sgml
XML	11	5	16	16	3	0	13	MOD	alter_extension.sgml	alter_extension.sgml
XML	6	5	4	11	1	0	10	MOD	alter_foreign_data_wrapper.sgml	alter_foreign_data_wrapper.sgml
XML	50	0	4	50	5	0	45	MOD	alter_foreign_table.sgml	alter_foreign_table.sgml
XML	17	0	4	17	1	0	16	MOD	alter_index.sgml	alter_index.sgml
XML	6	0	4	6	1	0	5	MOD	alter_materialized_view.sgml	alter_materialized_view.sgml
XML	142	0	0	142	23	0	119	NEW		alter_system.sgml
XML	87	23	5	110	4	0	106	MOD	alter_table.sgml	alter_table.sgml
XML	6	2	4	8	3	0	5	MOD	alter_tablespace.sgml	alter_tablespace.sgml
XML	4	1	4	5	1	0	4	MOD	alter_tsdictionary.sgml	alter_tsdictionary.sgml
XML	25	3	12	28	1	0	27	MOD	alter_view.sgml	alter_view.sgml
XML	11	8	16	19	3	0	16	MOD	comment.sgml	comment.sgml
XML	39	7	4	46	4	0	42	MOD	copy.sgml	copy.sgml
XML	308	14	4	322	27	0	295	MOD	create_aggregate.sgml	create_aggregate.sgml
XML	4	0	15	4	1	0	3	MOD	create_cast.sgml	create_cast.sgml
XML	10	0	4	10	2	0	8	MOD	create_database.sgml	create_database.sgml
XML	4	4	4	8	1	0	7	MOD	create_foreign_data_wrapper.sgml	create_foreign_data_wrapper.sgml
XML	4	1	4	5	1	0	4	MOD	create_foreign_table.sgml	create_foreign_table.sgml
XML	5	9	4	14	1	0	13	MOD	create_function.sgml	create_function.sgml
XML	4	1	4	5	1	0	4	MOD	create_index.sgml	create_index.sgml
XML	8	0	4	8	3	0	5	MOD	create_rule.sgml	create_rule.sgml
XML	4	1	7	5	1	0	4	MOD	create_sequence.sgml	create_sequence.sgml
XML	56	5	4	61	5	0	56	MOD	create_table.sgml	create_table.sgml
XML	4	2	12	6	1	0	5	MOD	create_table_as.sgml	create_table_as.sgml
XML	33	1	4	34	4	0	30	MOD	create_tablespace.sgml	create_tablespace.sgml
XML	13	18	4	31	2	0	29	MOD	create_trigger.sgml	create_trigger.sgml
XML	173	8	71	181	16	0	165	MOD	create_view.sgml	create_view.sgml
XML	17	0	4	17	2	0	15	MOD	createuser.sgml	createuser.sgml
XML	20	9	10	29	2	0	27	MOD	discard.sgml	discard.sgml
XML	56	3	4	59	10	0	49	MOD	drop_aggregate.sgml	drop_aggregate.sgml
XML	15	10	11	25	2	0	23	MOD	explain.sgml	explain.sgml
XML	6	5	4	11	1	0	10	MOD	grant.sgml	grant.sgml
XML	16	0	4	16	3	0	13	MOD	initdb.sgml	initdb.sgml
XML	79	9	4	88	6	0	82	MOD	pg_basebackup.sgml	pg_basebackup.sgml
XML	4	0	19	4	1	0	3	MOD	pg_config-ref.sgml	pg_config-ref.sgml
XML	5	1	4	6	1	0	5	MOD	pg_ctl-ref.sgml	pg_ctl-ref.sgml
XML	16	2	4	18	2	0	16	MOD	pg_dump.sgml	pg_dump.sgml
XML	15	0	4	15	2	0	13	MOD	pg_dumpall.sgml	pg_dumpall.sgml
XML	5	2	4	7	1	0	6	MOD	pg_isready.sgml	pg_isready.sgml
XML	37	9	32	46	3	0	43	MOD	pg_receivexlog.sgml	pg_receivexlog.sgml
XML	373	0	0	373	44	0	329	NEW		pg_recvlogical.sgml
XML	5	3	4	8	1	0	7	MOD	pg_resetxlog.sgml	pg_resetxlog.sgml
XML	20	5	4	25	2	0	23	MOD	pg_restore.sgml	pg_restore.sgml
XML	8	2	5	10	2	0	8	MOD	postgres-ref.sgml	postgres-ref.sgml
XML	93	116	33	209	5	0	204	MOD	psql-ref.sgml	psql-ref.sgml
XML	36	1	4	37	2	0	35	MOD	refresh_materialized_view.sgml	refresh_materialized_view.sgml
XML	4	2	17	6	1	0	5	MOD	reindex.sgml	reindex.sgml
XML	4	2	4	6	1	0	5	MOD	rollback.sgml	rollback.sgml
XML	11	7	16	18	3	0	15	MOD	security_label.sgml	security_label.sgml
XML	142	34	69	176	18	0	158	MOD	select.sgml	select.sgml
XML	4	3	7	7	1	0	6	MOD	select_into.sgml	select_into.sgml
XML	13	3	5	16	2	0	14	MOD	set.sgml	set.sgml
XML	4	2	6	6	1	0	5	MOD	set_constraints.sgml	set_constraints.sgml
XML	11	2	12	13	2	0	11	MOD	set_transaction.sgml	set_transaction.sgml
XML	7	2	4	9	1	0	8	MOD	vacuum.sgml	vacuum.sgml
XML	24	0	4	24	3	0	21	MOD	vacuumdb.sgml	vacuumdb.sgml
XML	5	0	3	5	0	0	5	MOD	reference.sgml	reference.sgml
XML	140	62	41	202	14	0	188	MOD	regress.sgml	regress.sgml
XML	0	34	0	34	0	0	34	MOD	release-7.4.sgml	release-7.4.sgml
XML	0	35	0	35	0	0	35	MOD	release-8.0.sgml	release-8.0.sgml
XML	0	21	0	21	0	0	21	MOD	release-8.1.sgml	release-8.1.sgml
XML	0	17	0	17	0	0	17	MOD	release-8.2.sgml	release-8.2.sgml
XML	0	22	0	22	0	0	22	MOD	release-8.3.sgml	release-8.3.sgml
XML	1106	31	4	1137	180	0	957	MOD	release-8.4.sgml	release-8.4.sgml
XML	2586	30	4	2616	402	0	2214	MOD	release-9.0.sgml	release-9.0.sgml
XML	2864	34	4	2898	440	0	2458	MOD	release-9.1.sgml	release-9.1.sgml
XML	3299	32	4	3331	504	0	2827	MOD	release-9.2.sgml	release-9.2.sgml
XML	6272	7	0	6279	870	0	5409	MOD	release-9.3.sgml	release-9.3.sgml
XML	4990	0	0	4990	759	0	4231	NEW		release-9.4.sgml
XML	0	25	0	25	0	0	25	MOD	release-old.sgml	release-old.sgml
XML	1	1	3	2	0	0	2	MOD	release.sgml	release.sgml
XML	12	24	6	36	0	0	36	MOD	rules.sgml	rules.sgml
XML	82	47	4	129	7	0	122	MOD	runtime.sgml	runtime.sgml
XML	4	8	0	12	0	0	12	MOD	sepgsql.sgml	sepgsql.sgml
XML	16	0	0	16	1	0	15	MOD	sources.sgml	sources.sgml
XML	87	0	0	87	5	0	82	MOD	spgist.sgml	spgist.sgml
XML	88	1	88	89	44	0	45	MOD	spi.sgml	spi.sgml
XML	27	0	27	27	0	0	27	MOD	sslinfo.sgml	sslinfo.sgml
XML	0	1	14	1	0	0	1	MOD	standalone-install.sgml	standalone-install.sgml
XML	28	5	1	33	5	0	28	MOD	storage.sgml	storage.sgml
XML	147	29	1	176	12	0	164	MOD	syntax.sgml	syntax.sgml
XML	42	0	0	42	7	0	35	NEW		test-decoding.sgml
XML	71	0	0	71	10	0	61	NEW		test-shm-mq.sgml
XML	19	5	13	24	1	0	23	MOD	textsearch.sgml	textsearch.sgml
XML	3	11	0	14	0	0	14	MOD	trigger.sgml	trigger.sgml
XML	78	11	2	89	4	0	85	MOD	typeconv.sgml	typeconv.sgml
XML	33	0	5	33	3	0	30	MOD	uuid-ossp.sgml	uuid-ossp.sgml
XML	1	4	0	5	0	0	5	MOD	wal.sgml	wal.sgml
XML	358	23	0	381	45	0	336	MOD	xaggr.sgml	xaggr.sgml
XML	30	6	2	36	4	0	32	MOD	xfunc.sgml	xfunc.sgml
XML	11	1	0	12	0	0	12	MOD	xindex.sgml	xindex.sgml
XML	0	3	0	3	0	0	3	MOD	xml2.sgml	xml2.sgml
XML	0	1	1	1	0	0	1	MOD	xtypes.sgml	xtypes.sgml

Diffcount [H:\9.4\postgresql-9.3.1_sgml] and [H:\9.4\postgresql-9.4.4_sgml] result:

LANG	ADD	MOD	DEL	A&M	BLK	CMT	NBNC	RATE
-----------------------------------------------------------------------
XML	31476	2455	1793	33931	4055	0	29876	0.12
-----------------------------------------------------------------------
  Convert all NBNC lines to standard C 
      Total: 3585.12  (standard C lines)


```