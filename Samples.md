Some samples you can use in the IntelliFind window

    // Find top 100 longest methods  ordered descending by number of lines
    int LineCount(FileLinePositionSpan linespan) => linespan.EndLinePosition.Line - linespan.StartLinePosition.Line;
    AllNodes.OfType<MemberDeclarationSyntax>().OrderByDescending(e=>  LineCount(e.GetLocation().GetLineSpan())).Take(100)


    // All variables named ‘goldCustomer’
    AllNodes.OfType<VariableDeclaratorSyntax>().Where(v=>v.Identifier.Text=="goldCustomer")


    // Find all methods with parameters "name" ,"dateOfBirth", "address" 
    AllNodes.OfType<ParameterListSyntax>()
     .Where(pl => pl.Parameters.Select(param => param.Identifier.Text)
      .SequenceEqual(new[] {"name", "dateOfBirth", "address"}))
