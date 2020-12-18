En esta pagina vamos a ver como se escribe un formulario web que haga uso de un formulario wizard para avanzar a través de él mediante botones que permitirán navegar entre las distintas paginas que componen el formulario

El formulario debe ser divido en varias paginas, a su vez cada pagina posee al menos dos botones para poder ir a la pagina anterior (a excepción de la primer pagina) o hacia la siguiente pagina (a excepción de la ultima).

Ref: https://www.dnndev.com/Learn/Guide/Article/creating-wizard-form-xmod-pro

El codigo del formulario desarrolla se encuentra: https://github.com/gisminero/rpm/blob/diegoc/Portals/_default/XModPro/Forms/0/wizardtest.ascx

Paso 1. crear el formulario en html para luego ser divido en pasos:
Para esto podemos copiar el ejemplo de la pagina de referencia, resultando:
`
<AddForm>
  <ScriptBlock BlockType="HeadScript" RegisterOnce="True" ScriptId="KBXM_Style_Article">
    <style type="text/css">
      ...
    </style>
  </ScriptBlock>
  <div class="xmp-form xmp-Article">
    <div class="xmp-form-row">
      <Label CssClass="xmp-form-label NormalBold" For="Title">
        Title
      </Label>
      <TextBox Id="Title" Width="250" MaxLength="80" DataField="Title" DataType="string">
      </TextBox>
      <Validate Target="Title" CssClass="NormalRed xmp-validation" Type="required" Text="**" Message="A Title is required">
      </Validate>
    </div>
    <div class="xmp-form-row">
      <Label CssClass="xmp-form-label NormalBold" For="AuthorId">
        Author
      </Label>
      <DropDownList Id="AuthorId" DataField="AuthorId" DataSourceId="dsAuthors" DataTextField="Name" DataValueField="AuthorId" AppendDataBoundItems="true" DataType="int32">
        <ListItem Value="">
          (Select One)
        </ListItem>
      </DropDownList>
      <Validate Target="AuthorId" CssClass="NormalRed xmp-validation" Type="required" Text="**" Message="An author is required">
      </Validate>
    </div>
    <div class="xmp-form-row">
      <Label CssClass="xmp-form-label NormalBold" For="Synopsis">
        Synopsis
      </Label>
      <TextArea Id="Synopsis" Height="80" Width="400" Nullable="true" DataField="Synopsis" DataType="string">
      </TextArea>
    </div>
    <ValidationSummary CssClass="NormalRed xmp-validation" Id="vsXMP_Articles">
    </ValidationSummary>
    <div class="xmp-form-row">
      <Label class="xmp-form-label NormalBold">
        &nbsp;
      </Label>
      <UpdateButton Text="Update">
      </UpdateButton>
      <CancelButton Text="Cancel" style="margin-left: 12px;" Visible="true">
      </CancelButton>
    </div>
  </div>
</AddForm>
`

Paso 2. se deben agrar las siguientes etiquetas para dividir el formulario html en pasos de wizard, un ejemplo de codigo es:
`
<div id="wizard-step-1" class="wizard-step">
  <!-- Step One controls go here -->
</div>
<div id="wizard-step-2" class="wizard-step">
  <!-- Step Two controls go here -->
</div>
<div id="wizard-step-3" class="wizard-step">
  <!-- Step Three controls go here -->
</div>
`

Paso 3. Agregar el código de los botones de navegación para cada página.
dentro de cada "step" definido en el paso 2, se debe agregar el codigo de los botones como los siguientes:
`<div>
        <a href="#" data-step="1" class="wizard-nav dnnSecondaryAction">&lt;&lt; Back</a>
        <a href="#" data-step="3" class="wizard-nav dnnSecondaryAction">Next &gt;&gt;</a>
      </div>`
esto se hace antes de la etiqueta </div> que cierra cada pagina
Paso 4
En este paso se debe agregar el codigo jquery que hará la funcion de ocultar o mostrar cada paso al cambiar de uno al otro.
`
<jQueryReady>
    $('.wizard-step').hide();
    $('#wizard-step-1').show();
    $('.wizard-nav').on('click', function(e) {
        e.preventDefault();
      var stepNum = parseInt($(this).data('step'));
      $('.wizard-step').hide();
      switch (stepNum) {
        case 1: 
          $('#wizard-step-1').fadeIn();
          break;
        case 2:
          $('#wizard-step-2').fadeIn();
          break;
        case 3:
          $('#wizard-step-3').fadeIn();
          break;
      }
    });
  </jQueryReady>
`