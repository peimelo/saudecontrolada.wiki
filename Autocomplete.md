`app/views/exames/_form.html.erb`:
    
    <div class="col-xs-4">
      <%= f.input :exame_pai, input_html: { data: { autocomplete_source: exames_path } } %>
    </div>

`assets/javascripts/autocomplete_custom.js`:

    $(function() {
      $('#exame_exame_pai').autocomplete({
        minLength: 2,
        source: $('#exame_exame_pai').data('autocomplete-source')
      });
    });

`app/controllers/exames_controller.rb`:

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

`app/model/exame.rb`:

    scope :listar_com_hierarquia, ->(search = nil) {
      select(:id, :nome, :parent_id, :unidade_id)
        .search(search)
        .includes(:pai, :unidade)
        .sort{ |a,b| a.obter_hierarquia <=> b.obter_hierarquia }
    }

