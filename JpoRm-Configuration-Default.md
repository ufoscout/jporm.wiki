Straightforward creation of a new instance of JPO:

    import javax.sql.DataSource;
    import com.jporm.rm.session.datasource.JPODataSourceBuilder;
    ...
    
    // Use your DataSource as parameter here
    public JpoRm newInstance(DataSource datasource) {
    	//Use the JPODataSourceBuilder to create a new instance of JPO
    	return new JPODataSourceBuilder().build(datasource);
    }



