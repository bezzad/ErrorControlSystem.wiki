### [Go to Home](https://github.com/Behzadkhosravifar/ErrorControlSystem/wiki)
------------------------------------------------

## How to Create SQL Database easily

Run these scripts on your database to create tables:

SQL Script to create __ErrorLog__ table:

```SQL

CREATE TABLE [dbo].[ErrorLog]( 
		[ErrorId] [bigint] IDENTITY(1,1) NOT NULL, 
		[ServerDateTime] [datetime] NULL, 
		[Host] [nvarchar](200) NULL, 
		[User] [nvarchar](200) NULL, 
		[IsHandled] [bit] NULL, 
		[Type] [varchar](200) NULL, 
		[AppName] [nvarchar](200) NULL, 
		[Data] [xml] NULL, 
		[CurrentCulture] [nvarchar](200) NULL, 
		[CLRVersion] [varchar](100) NULL, 
		[Message] [nvarchar](max) NULL, 
		[Source] [nvarchar](max) NULL, 
		[StackTrace] [nvarchar](max) NULL, 
		[ModuleName] [varchar](200) NULL, 
		[MemberType] [varchar](200) NULL, 
		[Method] [varchar](500) NULL, 
		[Processes] [nvarchar](max) NULL, 
		[ErrorDateTime] [datetime] NULL, 
		[OS] [varchar](1000) NULL, 
		[IPv4Address] [varchar](50) NULL, 
		[MACAddress] [varchar](50) NULL, 
		[HResult] [int] NULL, 
		[Line] [int] NULL, 
		[Column] [int] NULL,
		[DuplicateNo] [int] NULL, 
    	
		 CONSTRAINT [PK_ErrorLog] PRIMARY KEY CLUSTERED  
		( 
			[ErrorId] ASC 
		)WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY] 
		) ON [PRIMARY] 
		                    	           	 
		-- Object:  Default [DF_ErrorLog_ErrTime]    Script Date: 03/08/2015 12:22:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_ErrTime]  DEFAULT (getdate()) FOR [ServerDateTime] 
    	 
		-- Object:  Default [DF_ErrorLog_ErrorHost]    Script Date: 03/08/2015 12:22:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_ErrorHost]  DEFAULT (lower(host_name())) FOR [Host] 
    	 
		-- Object:  Default [DF_ErrorLog_ErrorSystemUser]    Script Date: 03/08/2015 12:22:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_ErrorSystemUser]  DEFAULT (lower(suser_sname())) FOR [User] 
    	 
		-- Object:  Default [DF_ErrorLog_IsHandled]    Script Date: 03/08/2015 12:22:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_IsHandled]  DEFAULT ((0)) FOR [IsHandled] 
    	 
		-- Object:  Default [DF_ErrorLog_Type]    Script Date: 03/08/2015 12:22:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_Type]  DEFAULT (''Exception'') FOR [Type] 
    	 
		-- Object:  Default [DF_ErrorLog_AppName]    Script Date: 03/08/2015 12:22:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_AppName]  DEFAULT (app_name()) FOR [AppName]
	             	
		-- Object:  Default [DF_ErrorLog_IPv4Address]    Script Date: 03/10/2015 12:44:27 
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_IPv4Address]  DEFAULT (''Network Not Available'') FOR [IPv4Address]

		-- Object:  Default [DF_ErrorLog_MACAddress]    Script Date: 03/10/2015 12:45:27
		ALTER TABLE [dbo].[ErrorLog] ADD  CONSTRAINT [DF_ErrorLog_MACAddress]  DEFAULT (''Network Not Available'') FOR [MACAddress]
```



SQL Script to create __Snapshots__ table:

```sql

CREATE TABLE [dbo].[Snapshots]( 
			[ErrorLogID] [int] NOT NULL, 
			[ScreenCapture] [image] NOT NULL, 
			 CONSTRAINT [PK_Snapshots] PRIMARY KEY CLUSTERED  
			( 
				[ErrorLogID] ASC 
			)WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY] 
			) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
```


SQL script to create __InsertErrorLog__ stored procedure:

```sql

CREATE PROCEDURE [dbo].[sp_InsertErrorLog] 
		@ServerDateTime DATETIME, 
		@Host VARCHAR(200), 
		@User VARCHAR(200), 
		@IsHandled BIT, 
		@Type VARCHAR(200), 
		@AppName VARCHAR(200), 
		@ScreenCapture IMAGE = NULL, 
		@CurrentCulture NVARCHAR(100) = NULL, 
		@CLRVersion VARCHAR(100) = NULL, 
		@Message NVARCHAR(MAX) = NULL, 
		@Source NVARCHAR(MAX) = NULL, 
		@StackTrace NVARCHAR(MAX) = NULL, 
		@ModuleName VARCHAR(200) = NULL, 
		@MemberType VARCHAR(200) = NULL, 
		@Method VARCHAR(500) = NULL, 
		@Processes VARCHAR(MAX) = NULL, 
		@ErrorDateTime DATETIME, 
		@OS VARCHAR(1000)  = NULL, 
		@IPv4Address VARCHAR(50) = NULL, 
		@MACAddress VARCHAR(50) = NULL, 
		@HResult INT, 
		@Line INT, 
		@Column INT,
		@Duplicate INT, 
		@Data XML = NULL 
		AS 
		DECLARE @ErrorLogID INT = 0 
		Declare @TempTable table 
		( 
			Drive nvarchar(1) 
			, MBfree bigint 
		) 
		Declare @MyDrive nvarchar(1) 
		Declare @FreeSpace bigint 
		BEGIN  
			BEGIN TRY	 
				BEGIN TRANSACTION 
					-- Check the error exist or not? if exist then just update that 
					IF ( Select COUNT(ErrorId) FROM [ErrorLog]  
						 WHERE HResult = @HResult AND  
							   Line = @Line AND
							   Method = @Method AND 
							   [User] = @User) > 0 
						-- Update error object from ErrorLog table 
						UPDATE dbo.ErrorLog SET DuplicateNo += 1  
							WHERE HResult = @HResult AND  
								  Line = @Line AND
								  Method = @Method AND 
								  [User] = @User 
					ELSE 
						BEGIN	            
							-- Insert error object into ErrorLog table 
							INSERT  INTO [ErrorLog] 
									   ([ServerDateTime] 
									   ,[Host] 
									   ,[User] 
									   ,[IsHandled] 
									   ,[Type] 
									   ,[AppName] 
									   ,[CurrentCulture] 
									   ,[CLRVersion] 
									   ,[Message] 
									   ,[Source] 
									   ,[StackTrace] 
									   ,[ModuleName] 
									   ,[MemberType] 
									   ,[Method] 
									   ,[Processes] 
									   ,[ErrorDateTime] 
									   ,[OS] 
									   ,[IPv4Address] 
									   ,[MACAddress] 
									   ,[HResult] 
									   ,[Line] 
									   ,[Column]
									   ,[DuplicateNo] 
									   ,[Data]) 
							VALUES  (	@ServerDateTime 
									   ,@Host 
									   ,@User 
									   ,@IsHandled 
									   ,@Type 
									   ,@AppName 
									   ,@CurrentCulture 
									   ,@CLRVersion 
									   ,@Message 
									   ,@Source 
									   ,@StackTrace 
									   ,@ModuleName 
									   ,@MemberType 
									   ,@Method 
									   ,@Processes 
									   ,@ErrorDateTime 
									   ,@OS 
									   ,@IPv4Address 
									   ,@MACAddress 
									   ,@HResult 
									   ,@Line
									   ,@Column
									   ,@Duplicate 
									   ,@Data 
									) 
							-- Set AutoId of ErrorLog table to @ErrorLogID for use in Snapshots table         
							SELECT @ErrorLogID = SCOPE_IDENTITY()	 
	 
							-- Get Free Space Of Database Drive 
							Insert Into @TempTable 
							exec  xp_fixeddrives 
							Select @MyDrive = SUBSTRING(physical_name,1,1) from sys.database_files 
							Select @FreeSpace = MBfree from @TempTable where Drive = @MyDrive 
							If @FreeSpace > 10240 -- If grater than 10GB 
								-- Save snapshot image		 
								-- Insert into error image into Snapshot								 
								if @ScreenCapture is not null 
									INSERT INTO [Snapshots] 
										   ([ErrorLogID] 
										   ,[ScreenCapture]) 
										VALUES 
										   (@ErrorLogID 
										   ,@ScreenCapture) 
						END	 
				COMMIT TRANSACTION 
			END TRY 
			BEGIN CATCH 
				ROLLBACK TRANSACTION 
	 
				DECLARE @ERROR_NUMBER INT , 
					@ERROR_STATE INT , 
					@ERROR_LINE INT , 
					@ERROR_PROCEDURE NVARCHAR(126) , 
					@ERROR_MESSAGE NVARCHAR(4000) 
	 
				SELECT  @ERROR_NUMBER = ERROR_NUMBER() , 
						@ERROR_PROCEDURE = ERROR_PROCEDURE() , 
						@ERROR_LINE = ERROR_LINE() , 
						@ERROR_MESSAGE = ERROR_MESSAGE() , 
						@ERROR_STATE = ERROR_STATE() 
	 
				IF @ERROR_NUMBER <> 50000 
					INSERT  INTO UsersManagements.dbo.ErrorLog 
							( [Type], 
							  [Line], 
							  [Message], 
							  [HResult], 
							  [Data] 
							) 
					VALUES  (  ''SqlException'' , 
							   @ERROR_LINE, 
							   @ERROR_MESSAGE, 
							   @ERROR_NUMBER, 
							   ( SELECT @ERROR_PROCEDURE [Procedure] 
							  FOR 
								XML PATH('''') , 
									ROOT(''Error'') 
							  ) 
							) 
	 
				RAISERROR(@ERROR_MESSAGE, 18, 255) 
			END CATCH 
		END
```

SQL script to create __GetErrorHandlingOptions__ stored function:

```SQL

CREATE	FUNCTION [dbo].[GetErrorHandlingOptions] ( )
		RETURNS INT As

		BEGIN
			DECLARE @AppName NVARCHAR(200) = APP_NAME();
			DECLARE @UserName NVARCHAR(200) = SYSTEM_USER;

			DECLARE @None INT = 0,
					@All INT = 0xFFFF,
					@DisplayUnhandledExceptions INT = 1,
					@ReportHandledExceptions INT = 2,
					@Snapshot INT = 4,
					@FetchServerDateTime INT = 8,
					@ResizeSnapshots INT = 16,
					@EnableNetworkSending INT = 32,
					@FilterExceptions INT = 64,
					@ExitApplicationImmediately INT = 128,
					@HandleProcessCorruptedStateExceptions INT = 256,
					@Default INT,
					@DisplayDeveloperUI INT = 512;
					
			SET @Default =  (@All - @ExitApplicationImmediately - @HandleProcessCorruptedStateExceptions);

			IF(CHARINDEX(''TestWinFormDotNet45'', @AppName) = 1 AND @UserName = ''DBITABRIZ\khosravifar.b'')
				RETURN (@Default)

			IF(CHARINDEX(''TestWinFormDotNet45'', @AppName) = 1)
				RETURN (@Default)
				
			RETURN @None
		END
```

In new version, just enough run the application and set the database name, the __ErrorControlSystem__ when can not found the database on then server, so try to create database, tables and stored procedure on your server.

Note:
>       Just be careful to set a correct Server name to create that database or tables.