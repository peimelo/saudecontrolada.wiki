Na view `app/views/exames/_form.html.erb`:
    
    <div class="col-xs-4">
      <%= f.input :exame_pai, input_html: { data: { autocomplete_source: exames_path } } %>
    </div>

No javasript `assets/javascripts/autocomplete_custom.js`:

    $(function() {
      $('#exame_exame_pai').autocomplete({
        minLength: 2,
        source: $('#exame_exame_pai').data('autocomplete-source')
      });
    });

No controller `app/controllers/exames_controller.rb`:

    def index
      if params[:term] # autocomplete
        @exames = Exame.listar_com_hierarquia(params[:term])
      else
        ...
      end
  
      respond_to do |format|
        format.json do
          render json: @exames.map(&:obter_hierarquia)
        end
        ...
      end
    end

No model `app/model/exame.rb`:

    scope :listar_com_hierarquia, ->(search = nil) {
      search(search)
        .includes(:pai, :unidade)
        .sort{ |a,b| a.obter_hierarquia <=> b.obter_hierarquia }
    }

