# PostgreSQL 9.4.4 和 9.3.1的sgml变更对比

```

LANG	ADD	MOD	DEL	A&M	BLK	CMT	NBNC	STATE	BASELINE FILE	TARGET FILE
XML	2	2	0	4	0	0	4	MOD	advanced.sgml.xml	advanced.sgml.xml
XML	13	0	0	13	3	0	10	MOD	array.sgml.xml	array.sgml.xml
XML	3	0	3	3	0	0	3	MOD	auth-delay.sgml.xml	auth-delay.sgml.xml
XML	54	25	24	79	2	0	77	MOD	auto-explain.sgml.xml	auto-explain.sgml.xml
XML	40	11	9	51	3	0	48	MOD	backup.sgml.xml	backup.sgml.xml
XML	94	12	0	106	7	0	99	MOD	bgworker.sgml.xml	bgworker.sgml.xml
XML	350	55	131	405	34	0	371	MOD	catalogs.sgml.xml	catalogs.sgml.xml
XML	5	0	0	5	0	0	5	MOD	citext.sgml.xml	citext.sgml.xml
XML	94	44	190	138	4	0	134	MOD	client-auth.sgml.xml	client-auth.sgml.xml
XML	959	449	166	1408	63	0	1345	MOD	config.sgml.xml	config.sgml.xml
XML	3	4	0	7	0	0	7	MOD	contrib.sgml.xml	contrib.sgml.xml
XML	111	33	57	144	15	0	129	MOD	datatype.sgml.xml	datatype.sgml.xml
XML	5	15	0	20	0	0	20	MOD	datetime.sgml.xml	datetime.sgml.xml
XML	2	5	4	7	0	0	7	MOD	ddl.sgml.xml	ddl.sgml.xml
XML	16	21	14	37	0	0	37	MOD	dfunc.sgml.xml	dfunc.sgml.xml
XML	0	13	0	13	0	0	13	MOD	diskusage.sgml.xml	diskusage.sgml.xml
XML	1	17	8	18	0	0	18	MOD	docguide.sgml.xml	docguide.sgml.xml
XML	5	6	14	11	0	0	11	MOD	ecpg.sgml.xml	ecpg.sgml.xml
XML	0	2	0	2	0	0	2	MOD	event-trigger.sgml.xml	event-trigger.sgml.xml
XML	28	10	0	38	2	0	36	MOD	extend.sgml.xml	extend.sgml.xml
XML	4	23	0	27	0	0	27	MOD	fdwhandler.sgml.xml	fdwhandler.sgml.xml
XML	15	3	0	18	2	0	16	MOD	file-fdw.sgml.xml	file-fdw.sgml.xml
XML	11	0	0	11	1	0	10	MOD	filelist.sgml.xml	filelist.sgml.xml
XML	1398	219	97	1617	76	0	1541	MOD	func.sgml.xml	func.sgml.xml
XML	0	0	24	0	0	0	0	MOD	geqo.sgml.xml	geqo.sgml.xml
XML	400	8	0	408	7	0	401	MOD	gin.sgml.xml	gin.sgml.xml
XML	178	0	0	178	5	0	173	MOD	gist.sgml.xml	gist.sgml.xml
XML	86	13	0	99	2	0	97	MOD	high-availability.sgml.xml	high-availability.sgml.xml
XML	0	1	0	1	0	0	1	MOD	hstore.sgml.xml	hstore.sgml.xml
XML	0	3	0	3	0	0	3	MOD	indexam.sgml.xml	indexam.sgml.xml
XML	26	1	0	27	1	0	26	MOD	indices.sgml.xml	indices.sgml.xml
XML	10	2	0	12	1	0	11	MOD	information_schema.sgml.xml	information_schema.sgml.xml
XML	11	9	0	20	1	0	19	MOD	install-windows.sgml.xml	install-windows.sgml.xml
XML	65	42	90	107	2	0	105	MOD	installation.sgml.xml	installation.sgml.xml
XML	2	1	0	3	0	0	3	MOD	isn.sgml.xml	isn.sgml.xml
XML	540	0	0	540	47	0	493	NEW		json.sgml.xml
XML	7	4	0	11	0	0	11	MOD	keywords.sgml.xml	keywords.sgml.xml
XML	34	48	10	82	3	0	79	MOD	libpq.sgml.xml	libpq.sgml.xml
XML	94	47	12	141	10	0	131	MOD	lobj.sgml.xml	lobj.sgml.xml
XML	640	0	0	640	74	0	566	NEW		logicaldecoding.sgml.xml
XML	90	35	7	125	8	0	117	MOD	maintenance.sgml.xml	maintenance.sgml.xml
XML	17	2	0	19	1	0	18	MOD	manage-ag.sgml.xml	manage-ag.sgml.xml
XML	96	27	4	123	5	0	118	MOD	monitoring.sgml.xml	monitoring.sgml.xml
XML	137	31	1	168	4	0	164	MOD	mvcc.sgml.xml	mvcc.sgml.xml
XML	0	2	7	2	0	0	2	MOD	nls.sgml.xml	nls.sgml.xml
XML	22	3	21	25	0	0	25	MOD	pageinspect.sgml.xml	pageinspect.sgml.xml
XML	0	1	0	1	0	0	1	MOD	passwordcheck.sgml.xml	passwordcheck.sgml.xml
XML	24	14	1	38	3	0	35	MOD	perform.sgml.xml	perform.sgml.xml
XML	15	0	4	15	2	0	13	MOD	pg_xlogdump.sgml.xml	pg_xlogdump.sgml.xml
XML	119	6	4	125	7	0	118	MOD	pgbench.sgml.xml	pgbench.sgml.xml
XML	33	36	4	69	3	0	66	MOD	pgcrypto.sgml.xml	pgcrypto.sgml.xml
XML	3	0	3	3	0	0	3	MOD	pgfreespacemap.sgml.xml	pgfreespacemap.sgml.xml
XML	68	0	0	68	11	0	57	NEW		pgprewarm.sgml.xml
XML	0	1	1	1	0	0	1	MOD	pgrowlocks.sgml.xml	pgrowlocks.sgml.xml
XML	76	22	5	98	4	0	94	MOD	pgstatstatements.sgml.xml	pgstatstatements.sgml.xml
XML	36	8	4	44	5	0	39	MOD	pgstattuple.sgml.xml	pgstattuple.sgml.xml
XML	11	24	7	35	1	0	34	MOD	pgupgrade.sgml.xml	pgupgrade.sgml.xml
XML	5	6	0	11	0	0	11	MOD	plhandler.sgml.xml	plhandler.sgml.xml
XML	113	94	27	207	7	0	200	MOD	plperl.sgml.xml	plperl.sgml.xml
XML	142	18	1	160	14	0	146	MOD	plpgsql.sgml.xml	plpgsql.sgml.xml
XML	15	12	1	27	1	0	26	MOD	plpython.sgml.xml	plpython.sgml.xml
XML	64	10	0	74	10	0	64	MOD	pltcl.sgml.xml	pltcl.sgml.xml
XML	62	0	0	62	10	0	52	MOD	postgres-fdw.sgml.xml	postgres-fdw.sgml.xml
XML	2	0	0	2	0	0	2	MOD	postgres.sgml.xml	postgres.sgml.xml
XML	195	18	1	213	9	0	204	MOD	protocol.sgml.xml	protocol.sgml.xml
XML	155	19	56	174	13	0	161	MOD	queries.sgml.xml	queries.sgml.xml
XML	122	25	22	147	4	0	143	MOD	recovery-config.sgml.xml	recovery-config.sgml.xml
XML	4	2	4	6	1	0	5	MOD	abort.sgml.xml	abort.sgml.xml
XML	2	0	0	2	0	0	2	MOD	allfiles.sgml.xml	allfiles.sgml.xml
XML	58	8	4	66	9	0	57	MOD	alter_aggregate.sgml.xml	alter_aggregate.sgml.xml
XML	11	5	16	16	3	0	13	MOD	alter_extension.sgml.xml	alter_extension.sgml.xml
XML	6	5	4	11	1	0	10	MOD	alter_foreign_data_wrapper.sgml.xml	alter_foreign_data_wrapper.sgml.xml
XML	50	0	4	50	5	0	45	MOD	alter_foreign_table.sgml.xml	alter_foreign_table.sgml.xml
XML	17	0	4	17	1	0	16	MOD	alter_index.sgml.xml	alter_index.sgml.xml
XML	6	0	4	6	1	0	5	MOD	alter_materialized_view.sgml.xml	alter_materialized_view.sgml.xml
XML	142	0	0	142	23	0	119	NEW		alter_system.sgml.xml
XML	87	23	5	110	4	0	106	MOD	alter_table.sgml.xml	alter_table.sgml.xml
XML	6	2	4	8	3	0	5	MOD	alter_tablespace.sgml.xml	alter_tablespace.sgml.xml
XML	4	1	4	5	1	0	4	MOD	alter_tsdictionary.sgml.xml	alter_tsdictionary.sgml.xml
XML	25	3	12	28	1	0	27	MOD	alter_view.sgml.xml	alter_view.sgml.xml
XML	11	8	16	19	3	0	16	MOD	comment.sgml.xml	comment.sgml.xml
XML	39	7	4	46	4	0	42	MOD	copy.sgml.xml	copy.sgml.xml
XML	308	14	4	322	27	0	295	MOD	create_aggregate.sgml.xml	create_aggregate.sgml.xml
XML	4	0	15	4	1	0	3	MOD	create_cast.sgml.xml	create_cast.sgml.xml
XML	10	0	4	10	2	0	8	MOD	create_database.sgml.xml	create_database.sgml.xml
XML	4	4	4	8	1	0	7	MOD	create_foreign_data_wrapper.sgml.xml	create_foreign_data_wrapper.sgml.xml
XML	4	1	4	5	1	0	4	MOD	create_foreign_table.sgml.xml	create_foreign_table.sgml.xml
XML	5	9	4	14	1	0	13	MOD	create_function.sgml.xml	create_function.sgml.xml
XML	4	1	4	5	1	0	4	MOD	create_index.sgml.xml	create_index.sgml.xml
XML	8	0	4	8	3	0	5	MOD	create_rule.sgml.xml	create_rule.sgml.xml
XML	4	1	7	5	1	0	4	MOD	create_sequence.sgml.xml	create_sequence.sgml.xml
XML	56	5	4	61	5	0	56	MOD	create_table.sgml.xml	create_table.sgml.xml
XML	4	2	12	6	1	0	5	MOD	create_table_as.sgml.xml	create_table_as.sgml.xml
XML	33	1	4	34	4	0	30	MOD	create_tablespace.sgml.xml	create_tablespace.sgml.xml
XML	13	18	4	31	2	0	29	MOD	create_trigger.sgml.xml	create_trigger.sgml.xml
XML	173	8	71	181	16	0	165	MOD	create_view.sgml.xml	create_view.sgml.xml
XML	17	0	4	17	2	0	15	MOD	createuser.sgml.xml	createuser.sgml.xml
XML	20	9	10	29	2	0	27	MOD	discard.sgml.xml	discard.sgml.xml
XML	56	3	4	59	10	0	49	MOD	drop_aggregate.sgml.xml	drop_aggregate.sgml.xml
XML	15	10	11	25	2	0	23	MOD	explain.sgml.xml	explain.sgml.xml
XML	6	5	4	11	1	0	10	MOD	grant.sgml.xml	grant.sgml.xml
XML	16	0	4	16	3	0	13	MOD	initdb.sgml.xml	initdb.sgml.xml
XML	79	9	4	88	6	0	82	MOD	pg_basebackup.sgml.xml	pg_basebackup.sgml.xml
XML	4	0	19	4	1	0	3	MOD	pg_config-ref.sgml.xml	pg_config-ref.sgml.xml
XML	5	1	4	6	1	0	5	MOD	pg_ctl-ref.sgml.xml	pg_ctl-ref.sgml.xml
XML	16	2	4	18	2	0	16	MOD	pg_dump.sgml.xml	pg_dump.sgml.xml
XML	15	0	4	15	2	0	13	MOD	pg_dumpall.sgml.xml	pg_dumpall.sgml.xml
XML	5	2	4	7	1	0	6	MOD	pg_isready.sgml.xml	pg_isready.sgml.xml
XML	37	9	32	46	3	0	43	MOD	pg_receivexlog.sgml.xml	pg_receivexlog.sgml.xml
XML	373	0	0	373	44	0	329	NEW		pg_recvlogical.sgml.xml
XML	5	3	4	8	1	0	7	MOD	pg_resetxlog.sgml.xml	pg_resetxlog.sgml.xml
XML	20	5	4	25	2	0	23	MOD	pg_restore.sgml.xml	pg_restore.sgml.xml
XML	8	2	5	10	2	0	8	MOD	postgres-ref.sgml.xml	postgres-ref.sgml.xml
XML	93	116	33	209	5	0	204	MOD	psql-ref.sgml.xml	psql-ref.sgml.xml
XML	36	1	4	37	2	0	35	MOD	refresh_materialized_view.sgml.xml	refresh_materialized_view.sgml.xml
XML	4	2	17	6	1	0	5	MOD	reindex.sgml.xml	reindex.sgml.xml
XML	4	2	4	6	1	0	5	MOD	rollback.sgml.xml	rollback.sgml.xml
XML	11	7	16	18	3	0	15	MOD	security_label.sgml.xml	security_label.sgml.xml
XML	142	34	69	176	18	0	158	MOD	select.sgml.xml	select.sgml.xml
XML	4	3	7	7	1	0	6	MOD	select_into.sgml.xml	select_into.sgml.xml
XML	13	3	5	16	2	0	14	MOD	set.sgml.xml	set.sgml.xml
XML	4	2	6	6	1	0	5	MOD	set_constraints.sgml.xml	set_constraints.sgml.xml
XML	11	2	12	13	2	0	11	MOD	set_transaction.sgml.xml	set_transaction.sgml.xml
XML	7	2	4	9	1	0	8	MOD	vacuum.sgml.xml	vacuum.sgml.xml
XML	24	0	4	24	3	0	21	MOD	vacuumdb.sgml.xml	vacuumdb.sgml.xml
XML	5	0	3	5	0	0	5	MOD	reference.sgml.xml	reference.sgml.xml
XML	140	62	41	202	14	0	188	MOD	regress.sgml.xml	regress.sgml.xml
XML	0	34	0	34	0	0	34	MOD	release-7.4.sgml.xml	release-7.4.sgml.xml
XML	0	35	0	35	0	0	35	MOD	release-8.0.sgml.xml	release-8.0.sgml.xml
XML	0	21	0	21	0	0	21	MOD	release-8.1.sgml.xml	release-8.1.sgml.xml
XML	0	17	0	17	0	0	17	MOD	release-8.2.sgml.xml	release-8.2.sgml.xml
XML	0	22	0	22	0	0	22	MOD	release-8.3.sgml.xml	release-8.3.sgml.xml
XML	1106	31	4	1137	180	0	957	MOD	release-8.4.sgml.xml	release-8.4.sgml.xml
XML	2586	30	4	2616	402	0	2214	MOD	release-9.0.sgml.xml	release-9.0.sgml.xml
XML	2864	34	4	2898	440	0	2458	MOD	release-9.1.sgml.xml	release-9.1.sgml.xml
XML	3299	32	4	3331	504	0	2827	MOD	release-9.2.sgml.xml	release-9.2.sgml.xml
XML	6272	7	0	6279	870	0	5409	MOD	release-9.3.sgml.xml	release-9.3.sgml.xml
XML	4990	0	0	4990	759	0	4231	NEW		release-9.4.sgml.xml
XML	0	25	0	25	0	0	25	MOD	release-old.sgml.xml	release-old.sgml.xml
XML	1	1	3	2	0	0	2	MOD	release.sgml.xml	release.sgml.xml
XML	12	24	6	36	0	0	36	MOD	rules.sgml.xml	rules.sgml.xml
XML	82	47	4	129	7	0	122	MOD	runtime.sgml.xml	runtime.sgml.xml
XML	4	8	0	12	0	0	12	MOD	sepgsql.sgml.xml	sepgsql.sgml.xml
XML	16	0	0	16	1	0	15	MOD	sources.sgml.xml	sources.sgml.xml
XML	87	0	0	87	5	0	82	MOD	spgist.sgml.xml	spgist.sgml.xml
XML	88	1	88	89	44	0	45	MOD	spi.sgml.xml	spi.sgml.xml
XML	27	0	27	27	0	0	27	MOD	sslinfo.sgml.xml	sslinfo.sgml.xml
XML	0	1	14	1	0	0	1	MOD	standalone-install.sgml.xml	standalone-install.sgml.xml
XML	28	5	1	33	5	0	28	MOD	storage.sgml.xml	storage.sgml.xml
XML	147	29	1	176	12	0	164	MOD	syntax.sgml.xml	syntax.sgml.xml
XML	42	0	0	42	7	0	35	NEW		test-decoding.sgml.xml
XML	71	0	0	71	10	0	61	NEW		test-shm-mq.sgml.xml
XML	19	5	13	24	1	0	23	MOD	textsearch.sgml.xml	textsearch.sgml.xml
XML	3	11	0	14	0	0	14	MOD	trigger.sgml.xml	trigger.sgml.xml
XML	78	11	2	89	4	0	85	MOD	typeconv.sgml.xml	typeconv.sgml.xml
XML	33	0	5	33	3	0	30	MOD	uuid-ossp.sgml.xml	uuid-ossp.sgml.xml
XML	1	4	0	5	0	0	5	MOD	wal.sgml.xml	wal.sgml.xml
XML	358	23	0	381	45	0	336	MOD	xaggr.sgml.xml	xaggr.sgml.xml
XML	30	6	2	36	4	0	32	MOD	xfunc.sgml.xml	xfunc.sgml.xml
XML	11	1	0	12	0	0	12	MOD	xindex.sgml.xml	xindex.sgml.xml
XML	0	3	0	3	0	0	3	MOD	xml2.sgml.xml	xml2.sgml.xml
XML	0	1	1	1	0	0	1	MOD	xtypes.sgml.xml	xtypes.sgml.xml

Diffcount [H:\9.4\postgresql-9.3.1_sgml] and [H:\9.4\postgresql-9.4.4_sgml] result:

LANG	ADD	MOD	DEL	A&M	BLK	CMT	NBNC	RATE
-----------------------------------------------------------------------
XML	31476	2455	1793	33931	4055	0	29876	0.12
-----------------------------------------------------------------------
  Convert all NBNC lines to standard C 
      Total: 3585.12  (standard C lines)


```